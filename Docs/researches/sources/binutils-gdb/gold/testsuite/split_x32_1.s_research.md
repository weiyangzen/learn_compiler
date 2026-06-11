# Research: sources/binutils-gdb/gold/testsuite/split_x32_1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_x32_1.s`
- Purpose: baseline x32 split-stack mutual-call fixture.
- Symbols/config: `fn1`, `fn2`, `%fs:0x40`, split-stack note. Role: validates ordinary split-stack call preservation/patching. Risk/study: uses `%r10d` for stack-probe temp, which is part of expected pattern.
