# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldr-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-bad.s`
Purpose: negative ARM-state load/store constraint test. Important symbols/config: writeback hazards, illegal `pc` literal offsets, bad register-index use, and store hazards. Dependencies: ARM load/store semantic validator. Integration role: catches constrained-unpredictable or undefined ARM forms. Risks/study: comments explain each invalid class.
