# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-delay.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-delay.s`
Purpose: large delay-slot regression for microMIPS branch-and-link variants (`bltzal`, `bltzals`, `bltzall`) using slot instructions that are themselves macros or immediate-sensitive encodings. Important configuration is `.set noreorder`; risk is fixed-size delay-slot legality, macro expansion in slots, and register/immediate combinations that may force unexpected 32-bit encodings.
