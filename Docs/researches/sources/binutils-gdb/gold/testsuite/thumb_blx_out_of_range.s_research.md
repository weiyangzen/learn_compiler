# Research: sources/binutils-gdb/gold/testsuite/thumb_blx_out_of_range.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/thumb_blx_out_of_range.s`
- Purpose: Thumb `blx` out-of-range fixture forcing stub generation.
- Symbols/config: padding, forced alignment, ARM/Thumb mode switches, forward-call placement at address `n*4+2`. Integration: tests linker’s handling of BLX range and low-bit semantics. Risk/study: comment says `blx` but source uses `bl` mnemonics in places; the target/mode context is the real test.
