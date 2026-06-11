# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_a1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_a1.s`
- Purpose: s390 adjustment-failure fixture with stack frame and direct `__morestack`/`fn2` calls.
- Symbols/config: CFI directives, `stm/lm`, `ahi` frame adjustment, split-stack note. Role: linker matcher should reject/diagnose. Risk/study: unwind annotations are present but not the test target.
