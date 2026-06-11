# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabav.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabav.s`
Positive `vabav` test driven by `all_rqq` macros over scalar GPR destinations and `q` sources for signed/unsigned 8/16/32-bit variants, plus valid `vpst`-controlled `t/e` forms. It integrates the mnemonic family into the assembler’s reduction-instruction path and shows that only non-SP/non-PC general registers are intended destinations.
