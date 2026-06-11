# Research: sources/binutils-gdb/gold/testsuite/split_i386_4.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_i386_4.s`
- Purpose: same as `3.s`, but adds `.note.GNU-no-split-stack` to permit otherwise failing adjustment.
- Symbols/config: split-stack plus no-split-stack notes. Role: tests override/escape hatch behavior. Risk/study: validates note precedence more than code generation.
