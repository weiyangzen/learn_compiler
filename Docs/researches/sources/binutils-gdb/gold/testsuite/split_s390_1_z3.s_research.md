# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_z3.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z3.s`
- Purpose: zarch conditional call with `ahi`-based extra stack demand.
- Symbols/config: descriptor constant `0x1000`. Role: checks linker computes adjusted requirement and preserves branch form. Risk/study: stack-growth arithmetic is the thing under test.
