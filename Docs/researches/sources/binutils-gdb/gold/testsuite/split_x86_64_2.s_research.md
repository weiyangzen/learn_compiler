# Research: sources/binutils-gdb/gold/testsuite/split_x86_64_2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_x86_64_2.s`
- Purpose: x86-64 split-stack callers to non-split `fn3`.
- Symbols/config: calls `fn3`, split-stack note. Role: expects `__morestack_non_split` path. Risk/study: paired with `_n.s`.
