# Research: sources/binutils-gdb/gold/testsuite/split_i386_2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_i386_2.s`
- Purpose: split-stack callers that invoke non-split `fn3`.
- Symbols/config: `fn1`, `fn2`, split-stack note only in this file. Role: linker should convert call path to `__morestack_non_split`. Risk/study: depends on pairing with `split_i386_n.s`.
