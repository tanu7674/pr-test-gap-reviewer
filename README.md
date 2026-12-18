# PR Test Gap Reviewer

**Designed by Tanu, built with help from Claude.**

PR Test Gap Reviewer looks at a code change and tells you what is not tested.

When a developer changes code, they open a pull request (PR). The reviewer reads that
PR and answers three questions:

1. **Which tests already check this change?**
2. **Which parts of the change have no test?** These are the "gaps".
3. **What tests should we add?** It writes those tests for you and proves that they work.

It works with any programming language and any test tool, for example pytest, Jest,
Vitest, JUnit, Playwright or Selenium. **You do not need the Claude app.**

## Benefits

| Benefit | What it means for you |
|---|---|
| Find missing tests before release | Bugs in untested code are caught in the PR, not by customers |
| Save testers' time | No more reading every PR by hand to work out what needs a test |
| Tests are written for you | New tests follow your team's own style, so they are easy to accept |
| Tests are proven to work | Each new test must pass on the new code and fail on the old code. A test that cannot catch a problem is flagged |
| Focus on what matters | Risky code, such as payments, login, customer data (KYC) and personal data, is shown first |
| Faster CI | It gives a command that runs only the tests affected by the change |
| Proof for audits | Each report lists the gaps and the tests that closed them. Useful in banking and other regulated work |
| Safe by design | It only suggests. It never changes the developer's code or merges anything |

## How it works

```mermaid
flowchart TD
    A[Command line] --> R
    B[Any AI assistant] --> R
    C[Build server: GitHub, GitLab, Jenkins, Azure] --> R
    P[(Your project: code, tests,<br/>coverage report, risk file)] --> R
    subgraph R[PR Test Gap Reviewer]
        direction TB
        S1[1. Read the change<br/>finds each changed function and how risky it is]
        S2[2. Find tests that run it<br/>uses the coverage report, or reads the code]
        S3[3. Find the gaps<br/>would any test fail if this change broke?]
        S4[4. Write new tests<br/>copies your team's test style]
        S5[5. Prove the new tests<br/>must pass on new code and fail on old code]
        S1 --> S2 --> S3 --> S4 --> S5
    end
    R --> O1[Gap report, riskiest first]
    R --> O2[New tests on a separate branch]
    O1 --> H[A person reviews and accepts]
    O2 --> H
```

Steps 1, 2 and 5 are plain code, so the checks are exact and the AI never grades its own
tests. Steps 3 and 4 use an AI model.

## Three ways to use it

| Way | What it is | Needs the Claude app? |
|---|---|---|
| A. Command-line tool | `qe-pr-review`, a Python tool you install with pip | No |
| B. Instructions for any AI assistant | [`portable/AGENTS.md`](portable/AGENTS.md) | No |
| C. Claude skill | [`skills/pr-test-gap-reviewer/SKILL.md`](skills/pr-test-gap-reviewer/SKILL.md) | Claude Code or the Claude app |

Pick **one**.

### Option A: command-line tool (best for teams and build servers)

1. Install it (needs Python 3.10 or newer and Git):

   ```bash
   pip install git+https://github.com/tanu7674/pr-test-gap-reviewer
   ```

   Everything it needs comes with it. You do not install Claude Code, Node.js or any app.

2. Tell it which AI to use. Set **one** of these:

   | Your AI | What to set |
   |---|---|
   | Anthropic API | `ANTHROPIC_API_KEY` |
   | Amazon Bedrock | `CLAUDE_CODE_USE_BEDROCK=1`, `AWS_REGION` and your normal AWS sign-in |
   | Google Vertex AI | `CLAUDE_CODE_USE_VERTEX=1`, `ANTHROPIC_VERTEX_PROJECT_ID` and your gcloud sign-in |
   | Microsoft Foundry | `CLAUDE_CODE_USE_FOUNDRY=1`, `ANTHROPIC_FOUNDRY_RESOURCE`, and `ANTHROPIC_FOUNDRY_API_KEY` or `az login` |
   | Your company's AI gateway | `ANTHROPIC_BASE_URL` |
   | No AI | Nothing. You get a free coverage-only report |

3. Check it: `qe-pr-review --check` tells you which AI it found, or what is missing.

4. Run a review from your project folder:

   ```bash
   git fetch origin main
   qe-pr-review --base origin/main
   ```

   The report is saved in `qe-out/review.md`. New tests that passed the check are listed
   in `qe-out/verified-tests.txt`.

More detail, including corporate proxies: [docs/run-anywhere.md](docs/run-anywhere.md).

### Option B: any AI coding assistant

[`portable/AGENTS.md`](portable/AGENTS.md) holds the same review method in plain words.
Put it where your assistant reads instructions:

| Assistant | Where to put the file |
|---|---|
| Codex, Cursor, GitHub Copilot coding agent, and other tools that read AGENTS.md | `AGENTS.md` at the top of your project |
| GitHub Copilot chat | `.github/copilot-instructions.md` |
| Gemini CLI | `GEMINI.md` |
| Any chat assistant | Paste the file into the chat, then paste your code change |

Then ask: *"Review my changes against main for test gaps."*

Option A is more reliable, because it always proves each new test by running it on the
old and the new code.

### Option C: Claude skill

- **Claude Code, just for you:** copy the folder `skills/pr-test-gap-reviewer` into
  `~/.claude/skills/`. Type `/skills` in Claude Code to check that it is there.
- **Claude Code, for a whole team:** copy it into your project at
  `.claude/skills/pr-test-gap-reviewer/` and commit it.
- **Claude app:** zip the `pr-test-gap-reviewer` folder (the zip must contain
  `pr-test-gap-reviewer/SKILL.md`). Turn on code execution in Settings, then upload the
  zip under Plugins or Skills.

Then ask: *"Review PR #42 for test gaps"*.

## Run it on every pull request

| Where | File to copy |
|---|---|
| GitHub | [`examples/github-workflow-python.yml`](examples/github-workflow-python.yml) or [`-js.yml`](examples/github-workflow-js.yml), into `.github/workflows/` |
| GitLab | [`examples/ci/gitlab-ci.yml`](examples/ci/gitlab-ci.yml) |
| Jenkins | [`examples/ci/Jenkinsfile`](examples/ci/Jenkinsfile) |
| Azure DevOps | [`examples/ci/azure-pipelines.yml`](examples/ci/azure-pipelines.yml) |
| Anything else | [`examples/ci/any-ci.sh`](examples/ci/any-ci.sh) |

On GitHub, add your key as a repository secret named `ANTHROPIC_API_KEY`. Without it, the
Action still posts a free coverage-only report. All Action inputs are listed in
[`action.yml`](action.yml).

## How to test that it works

Do this once, before you use it on real work. It takes about 10 minutes.

1. **Make a small practice change.** In any project with tests, create a new branch and
   add one small new feature, such as a new check on an input field. Do not add a test.
2. **Run a review:**

   ```bash
   qe-pr-review --check                        # which AI it will use
   qe-pr-review --base origin/main --dry-run   # free report, no AI
   qe-pr-review --base origin/main             # full report and new tests
   ```

   (With Option B or C, ask: *"Review my changes on this branch against main for test
   gaps, and draft verified tests for the top 3."*)
3. **Check the report.** You should see a summary line, a table of gaps that includes the
   feature you added, and the tests that already run the changed code.
4. **Check the new tests.** Each should say **verified**: it passes with your change and
   fails without it. Run your normal test command to see them pass.
5. **Delete the practice branch.**

## How to read the results

| Word | Meaning | What to do |
|---|---|---|
| Gap | A change that no test would catch if it broke | Add the suggested test, or explain why none is needed |
| High risk | Money, login, customer or personal data | Fix before merging |
| Medium risk | Normal business logic | Fix in this PR if you can |
| Low risk | Text, settings or docs | Optional |
| Verified | The new test passes with the change and fails without it | Safe to add |
| Weak | The new test passes even without the change, so it may not check anything | Improve it or drop it |
| Failing | The new test fails on the new code | Look closer. This may be a real bug |
| Error | The test could not be run | Usually missing setup. See below |

The reviewer only gives advice. Your team decides what blocks a merge. To fail a build on
an untested high-risk change, use `--blocking`.

### Tell it what is risky (optional)

Add `qe-risk.yml` to your project. Weight 5 is highest risk, 1 is lowest:

```yaml
rules:
  - glob: "src/payments/**"
    weight: 5
    tag: money-movement
  - glob: "src/ui/**"
    weight: 1
```

Without this file, it uses built-in hints: payments, login, KYC and personal data are
high risk.

### Turn on coverage for sharper results (optional)

| Your stack | Run this before the review |
|---|---|
| Python | `pytest --cov=. --cov-context=test` then `coverage json --show-contexts` |
| JavaScript with Jest | `npx jest --coverage --coverageReporters=lcov` |
| JavaScript with Vitest | `npx vitest run --coverage --coverage.reporter=lcov` |
| Java with Maven | `mvn test jacoco:report` |

## Safe use inside a company

- **Use the AI your company approved.** The reviewer sends the changed code and related
  tests to an AI model. Use a company account, or your company's own Amazon Bedrock,
  Google Vertex AI or Microsoft Foundry so the code stays in your cloud.
- **No passwords needed.** New tests use fake data, not real systems. Keep keys in your CI
  secret store, never in code or chat.
- **It does not change your app code.** It only adds test files, on a separate branch. It
  never pushes to someone else's branch and never merges.
- **Run it where you run tests today**, such as a laptop or CI. Never point it at
  production systems.
- **Cost.** Each run stops at a spending limit you set (`--budget-usd`, 3 US dollars by
  default). With no AI set up, it is free.

## Common problems

| Problem | Fix |
|---|---|
| The report says "coverage-only" | No AI is set up. Run `qe-pr-review --check` to see what is missing |
| `qe-pr-review: command not found` | Python's scripts folder is not on your PATH. Use `pipx install` instead of `pip install` |
| Every new test shows Error | The project's packages are not installed. Run your install command first, or pass `--setup-cmd "npm ci"` |
| "Exercised by" looks rough | There is no coverage report. Turn on coverage (above) |
| Many tests are Weak | Normal for a pure clean-up change. Otherwise ask for stronger checks |
| It is slow on a big PR | Use `--no-author` (report only) or `--max-tests 3` |

## For developers

```bash
pip install -e ".[dev]"
pytest -q && ruff check src tests
```

| Part | File |
|---|---|
| Read the diff, find changed functions | `src/qe_agents/pr_gap_reviewer/diff.py` |
| Read coverage (Cobertura, LCOV, coverage.py JSON) | `coverage.py` |
| Risk scores | `risk.py` |
| AI steps: find gaps, write tests | `agent.py` |
| Prove tests (pass at head, fail at base) | `verifier.py` |
| Choose the AI provider | `providers.py` |
| Report | `report.py` |

Ideas and fixes are welcome. Please open an issue first for big changes.

## License

[MIT](LICENSE). Free to use, change and share, including at work.
