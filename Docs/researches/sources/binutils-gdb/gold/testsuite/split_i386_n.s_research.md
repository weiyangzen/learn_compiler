# Research: sources/binutils-gdb/gold/testsuite/split_i386_n.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_i386_n.s`
- Purpose: non-split callee `fn3` for i386 split-stack tests.
- Symbols/config: simple `ret`, only `.note.GNU-stack`. Integration: distinguishes split vs non-split linkage paths. Risk/study: intentionally tiny to isolate linker transformation.
