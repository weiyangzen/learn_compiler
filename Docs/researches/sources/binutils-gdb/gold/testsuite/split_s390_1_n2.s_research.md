# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_n2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_n2.s`
- Purpose: short sibling-call case meant to fail matcher logic.
- Symbols/config: `j fn2` in split-stack function. Role: ensures linker reports unsupported transformation. Risk/study: negative regression test for too-aggressive rewriting.
