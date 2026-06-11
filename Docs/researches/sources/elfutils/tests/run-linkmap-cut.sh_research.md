# Research: sources/elfutils/tests/run-linkmap-cut.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-linkmap-cut.sh`
Purpose: regression for stack unwinding/symbolization from a deliberately truncated core-file link map.

Important symbols/configuration: comments explain `_r_debug.r_map` was patched and `NT_FILE` paths relativized. `stack --core=... -e ... -m >bt || true` tolerates nonzero exit, then `grep` asserts the top two frames.

Dependencies/integration: depends on `src/stack`, fixture executable/core/shared object, `grep`, and `test-subr.sh`. It validates fallback behavior when the dynamic loader link map is incomplete.

Risks/study notes: this is brittle to backtrace formatting changes. Important edge case: the test allows `stack` to partially fail as long as essential symbolization survives.
