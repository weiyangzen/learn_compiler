# Research: sources/binutils-gdb/gold/testsuite/split_x86_64_4.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_x86_64_4.s`
- Purpose: permitted-adjustment case using no-split note.
- Symbols/config: same body as `3.s` plus `.note.GNU-no-split-stack`. Role: checks metadata escape hatch. Risk/study: behavior depends on linker honoring both notes.
