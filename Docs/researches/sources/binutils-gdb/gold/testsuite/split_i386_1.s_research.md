# Research: sources/binutils-gdb/gold/testsuite/split_i386_1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_i386_1.s`
- Purpose: i386 split-stack input with two split-stack functions calling each other.
- Symbols/config: `fn1`, `fn2`, `.note.GNU-split-stack`, stack checks against `%gs:0x30`. Role: baseline case where linker may adjust calls but keep split-stack flow. Risk/study: exact prologue shape matters for pattern recognizer.
