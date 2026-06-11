# Research: sources/binutils-gdb/gas/testsuite/gas/arm/nomapping.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/nomapping.s`
Test for mapping-symbol handling in mixed ARM/Thumb/data sections, including obsolete ARMCC-style mapping names like `$m`, `$f`, `$p`. Its role is linker/ELF-tooling-adjacent: GAS must manage or ignore mapping symbols consistently without confusing them for user code labels.
