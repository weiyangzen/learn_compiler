# Research: sources/elfutils/tests/run-next-files.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-next-files.sh`
Purpose: same conceptual coverage as `run-get-files.sh`, but through `dwarf_next_lines`-style iteration implemented by `next-files`.

Important symbols/configuration: expected output keys on `off = <line-table-offset>` instead of CU metadata; includes classic, split DWARF, DWP, and stripped-to-`.debug_line`-only fixtures.

Dependencies/integration: depends on `next-files`, many fixtures, and `test-subr.sh`. It validates iteration over successive line tables independent of CU-walking APIs.

Risks/study notes: notable edge case is `dirs[0] = (null)` with only `.debug_line` retained. DWARF4 vs DWARF5 file-table conventions again show up in `file[0]`.
