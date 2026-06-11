# Research: sources/elfutils/tests/run-next-lines.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-next-lines.sh`
Purpose: line-table regression suite parallel to `run-get-lines.sh`, but using `dwarf_next_lines` iteration semantics.

Important symbols/configuration: expected output is grouped by `off = <line-table-offset>` and line count. Covers normal fixtures, a zero-line CU, `.debug_line`-only stripped input, and DWP fixtures.

Dependencies/integration: depends on `next-lines`, many fixtures, and `test-subr.sh`. Integration role is cross-checking alternate line-table traversal APIs against the same semantic expectations.

Risks/study notes: large expected blocks are fragile. The stripped-input case is valuable because paths become relative without `comp_dir`.
