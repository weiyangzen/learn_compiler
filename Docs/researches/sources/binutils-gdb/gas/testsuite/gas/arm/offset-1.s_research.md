# Research: sources/binutils-gdb/gas/testsuite/gas/arm/offset-1.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/offset-1.s`
Parser/relocation test for `#-0` versus `#0` in load/store offsets, including pre/post-index and writeback forms for `ldr/ldrh`. It exists because signed-zero formatting can affect canonicalization or relocation emission.
