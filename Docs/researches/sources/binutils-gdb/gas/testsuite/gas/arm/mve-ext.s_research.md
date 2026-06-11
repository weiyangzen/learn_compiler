# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-ext.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-ext.s`
Even smaller MVE gate test using only `.arch_extension mve` plus unified syntax to assemble `asrl`. This checks whether the extension directive alone flips the parser state; risk is ambiguity if default architecture assumptions change.
