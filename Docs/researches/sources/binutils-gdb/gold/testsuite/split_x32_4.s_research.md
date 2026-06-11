# Research: sources/binutils-gdb/gold/testsuite/split_x32_4.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_x32_4.s`
- Purpose: x32 permitted-adjustment case via `.note.GNU-no-split-stack`.
- Symbols/config: same as `3.s` plus no-split note. Role: ensures failure can be tolerated under opt-out metadata. Risk/study: metadata-driven behavior check.
