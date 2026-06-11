# Research: sources/binutils-gdb/gas/testsuite/gas/arm/noarm.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/noarm.s`
Mode-switch sanity test using `.arch` changes plus `.thumb`/`.arm` transitions around `nop` and `movw`. It verifies that architecture/mode state updates happen incrementally and that instructions legal in one mode remain validated correctly after switching.
