# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mul-overlap.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mul-overlap.s`
Baseline multiply-overlap test without an explicit enabling architecture; `foo` adds `umull` and `smlalbb` cases on top of `mul/mla/mls`. Its role is to pin default-parser behavior for overlapping operands, with risk centered on assembler diagnostics changing as architectural defaults or overlap checks evolve.
