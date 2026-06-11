# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-wdebug.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-wdebug.s`
Confirms `gas` accepts both unsuffixed `wdebug` and explicitly sized `wdebug.l` against `(%a0)`. Symbol `foo` provides a concrete function label for object output. This is a tiny mnemonic/size-suffix normalization test; risk is minimal but failures point straight at opcode table aliasing.
