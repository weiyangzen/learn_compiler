# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textpseudoop.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textpseudoop.s`
Purpose: integration test for all ARC extension pseudo-ops together. Important symbols/config: custom instructions, custom core register `mlx`, custom cond code `tst`, custom AUX register `aux_test`, then actual use. Dependencies: `.extInstruction`, `.extCoreRegister`, `.extCondCode`, `.extAuxRegister`. Integration role: verifies extension namespaces interoperate in one translation unit. Risks/study: compact end-to-end extensibility example.
