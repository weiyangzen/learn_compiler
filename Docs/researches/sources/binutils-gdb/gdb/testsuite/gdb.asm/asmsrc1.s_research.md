# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/asmsrc1.s

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/asmsrc1.s`
Purpose: primary source file for assembly-source debugging tests. It includes `common.inc` and `arch.inc`, defines `_start`, `main`, `foo3`, `exit`, a static function, and data vars with many “mark:” comments that the `.exp` side matches; risk is line-number sensitivity, explicitly warned in comments.
