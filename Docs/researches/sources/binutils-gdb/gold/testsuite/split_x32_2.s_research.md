# Research: sources/binutils-gdb/gold/testsuite/split_x32_2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_x32_2.s`
- Purpose: x32 split-stack callers into non-split `fn3`.
- Symbols/config: calls `fn3`, split-stack note. Role: linker should synthesize non-split transition logic. Risk/study: paired with `split_x32_n.s`.
