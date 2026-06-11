# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel16.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel16.s`
Purpose: 16-bit Intel-syntax regression file for `movsx`/`movzx`, 16-bit `lea` address forms, and suffixed memory-size mnemonics like `notw/notd`, `nopw/nopd`. Important symbols/config: `.code16`, DS-qualified absolute memory, mixed 16/32-bit register/address usage; integration role: validates Intel parser behavior in 16-bit mode with explicit size suffixes; risks/study notes: good study case for how GAS lets 32-bit registers and address-size overrides appear inside `.code16`.
