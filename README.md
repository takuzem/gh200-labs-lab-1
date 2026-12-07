## Lab 1: Core workflow mechanics (GH-200 prep)

**Workflow file:** `.github/workflows/lab1.yml`
**Goal:** practise the core workflow features tested in the GH-200 exam.
**Date completed:** 07/12/2026

### What the workflow does

| Job | Purpose |
|---|---|
| `prepare` | Writes a JSON list of Node versions to `$GITHUB_OUTPUT` as a job output |
| `test` | Matrix build with cache, env var, job summary, log commands, and artifact upload |
| `report` | Runs with `if: always()` and prints `needs.test.result` |

### Features practised

- Triggers: `workflow_dispatch`, `push` with `paths-ignore`
- `concurrency` with `cancel-in-progress`
- Least-privilege `permissions`
- Job outputs and `needs.<job>.outputs`
- Dynamic matrix with `fromJSON`, plus `exclude`, `include`, `fail-fast`, `max-parallel`
- `actions/cache` with `hashFiles` and `cache-hit`
- `$GITHUB_ENV`, `$GITHUB_STEP_SUMMARY`
- Workflow commands: `::group::`, `::notice::`, `::endgroup::`
- Artifacts with unique names (v4)
- `if: always()`, `needs.test.result`, `continue-on-error`, `timeout-minutes`

### Experiment log

| # | Experiment | Done | What I observed |
|---|---|---|---|
| 1 | Manual run, matrix size | [ ] | Jobs seen: 4 jobs |
| 2 | Re-run, cache hit | [ ] | First run cache-hit: blank space; second run: true |
| 3 | Changed `deps.txt` content | [ ] | Result: Cache hit false|
| 4 | Duplicate artifact name | [ ] | Error message: test (ubuntu-latest, 22, true) |
| 5 | `fail-fast` false vs true, `report` job | [ ] | With false: ___; with true: ___; `report` printed: ___ |
| 6 | Debug logging re-run | [ ] | Extra lines I found: ___ |
| 7 | Concurrency cancel | [ ] | First run status: ___ |
| 8 | `paths-ignore` on README commit | [ ] | Did a run start? ___ |

### What I learned

- `$GITHUB_ENV` values are available only in **later** steps, not the step that writes them.
- `fail-fast` defaults to `true`.
- A matrix can create at most 256 jobs.
- `include` adds combinations and `exclude` removes them.
- Artifact names in `upload-artifact` v4 must be unique within a run.
- `if: always()` lets `report` run even when `test` fails.
- Downstream jobs read outputs with `needs.<job>.outputs.<name>`, and the upstream job must declare `outputs:`.
- Something I found tricky or surprising: ___
