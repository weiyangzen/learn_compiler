# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/compare.sh

## Purpose
This shell script is a developer utility for comparing Menhir output between the current working tree and the last committed revision on one or more benchmark grammars.

## Important APIs/Data Structures
- Inputs are benchmark names under `../test/good`, optional per-benchmark `.flags` files, and optional environment variable `OPT`.
- It uses `_stage1/menhir.native` with a base option set `-v -lg 1`.
- Artifacts include `compile.new`, `compile.old`, `*.out.new`, `*.err.new`, `*.out.old`, and `*.err.old`.

## Control Flow
The script first builds and runs the current working tree against each requested grammar, capturing stdout and stderr separately. It then `git stash`es local changes, rebuilds the last committed tree, reruns the same inputs, restores the stash with `git stash pop`, and finally diffs old versus new stderr and stdout for every benchmark.

## Dependencies
It depends on `bash`, `make`, `git`, `diff`, the staged Menhir binary at `_stage1/menhir.native`, and benchmark files under `../test/good`.

## Integration Points
This is not part of Menhir’s compiled code path; it is a workflow helper for validating behavior changes in automaton/error-report generation.

## Risks
`git stash`/`git stash pop` makes this dangerous in a dirty tree, especially with conflicts or untracked files. The script also rebuilds twice and assumes `_stage1/menhir.native` and benchmark layouts are already available.

## Test/Build Signals
Its outputs are exactly the comparison signals: matching or differing generated stdout/stderr across revisions. A safe usage test should be done only in disposable or well-controlled working trees.
