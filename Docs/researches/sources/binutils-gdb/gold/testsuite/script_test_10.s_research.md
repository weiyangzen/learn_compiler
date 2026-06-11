# Research: sources/binutils-gdb/gold/testsuite/script_test_10.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_10.s`
- Purpose: input object with custom alloc sections `.sec0/.sec1/.sec2/.secz/.sec3` in non-sorted declaration order.
- Symbols/config: section payloads encode recognizable words except empty `.secz`. Integration: consumed by a linker-script section-order test. Risk/study: section names, not symbol names, are the actual test surface.
