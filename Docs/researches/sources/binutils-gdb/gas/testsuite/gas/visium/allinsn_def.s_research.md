# Research: sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_def.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_def.s`
Purpose: broad positive opcode matrix for baseline Visium ISA. Important symbols: `begin`, `nsrel`, `sreg`; covers memory ops, arithmetic, branch conditions, flag ops, immediates, and delay-slot style sequencing. Dependencies/integration: exercises opcode table, condition aliases, register classes, EAM access syntax, and range limits on immediate fields. Risks/study: foundational coverage file; later `gr5`/`gr6` variants extend it with newer features.
