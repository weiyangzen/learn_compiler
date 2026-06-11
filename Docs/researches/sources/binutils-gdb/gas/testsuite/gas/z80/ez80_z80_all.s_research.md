# Research: sources/binutils-gdb/gas/testsuite/gas/z80/ez80_z80_all.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/ez80_z80_all.s`
Purpose: exhaustive eZ80 instruction coverage while using 16-bit/Z80-style addresses for standard ops. Important symbols/configuration: similar extended feature set to `ez80_adl_all.s` but standard-address operands are `0x1234`, not 24-bit. Dependencies/integration: separates eZ80 ISA support from ADL address-width mode. Risks/study: compare against ADL file to isolate mode-specific encoding differences.
