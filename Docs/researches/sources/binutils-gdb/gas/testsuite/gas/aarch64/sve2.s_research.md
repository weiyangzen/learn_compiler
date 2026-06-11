# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2.s`
Primary positive SVE2 encoding corpus for AArch64 GAS, spanning a very large mnemonic surface with carefully chosen zero and nonzero registers to verify bit placement. Important details include `movprfx` pairings, immediate boundary commentary, indexed-lane forms, and many feature families; this file is the central integration baseline for SVE2 opcode encoding/regression.
