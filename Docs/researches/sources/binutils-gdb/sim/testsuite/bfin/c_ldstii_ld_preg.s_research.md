# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_preg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_preg.s`
Purpose: immediate-offset loads into pointer registers. Important symbols: sequential groups reload base pointers, then assign into `P1`-`P5`, `SP`, and `FP`; `CHECKREG` verifies the resulting pointer register bit patterns directly. Integration role: makes sure direct-address load forms write pointer-register destinations correctly. Risks/study notes: this file mutates `SP` and `FP` heavily, so the `I0/I2` save-restore scaffolding is essential to keep the harness stable.
