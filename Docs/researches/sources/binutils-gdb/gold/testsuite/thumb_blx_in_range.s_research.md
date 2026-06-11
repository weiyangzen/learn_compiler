# Research: sources/binutils-gdb/gold/testsuite/thumb_blx_in_range.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/thumb_blx_in_range.s`
- Purpose: Thumb/Thumb-2 `blx` in-range fixture, accounting for Thumb PC/bit-1 branch semantics.
- Symbols/config: ARM-mode targets, Thumb-mode callers, padding and `nop.n` to control branch base alignment. Integration: should not need veneers/stubs. Risk/study: comments explain non-obvious range math; alignment is essential.
