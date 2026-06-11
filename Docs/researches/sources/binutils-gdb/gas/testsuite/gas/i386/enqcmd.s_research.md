# Research: sources/binutils-gdb/gas/testsuite/gas/i386/enqcmd.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/enqcmd.s`
Purpose: positive test for `ENQCMD` and `ENQCMDS` in 32-bit mode. It includes `%ecx/%eax` and `%si/%ax` memory-register forms plus symbol/immediate memory references for `%cx`, in both syntaxes, so GAS must support both address-size flavors and direct memory expressions. Risk is especially around the unusual 16-bit register forms inside a 32-bit file.
