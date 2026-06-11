# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_ln.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_ln.s`
Purpose: Blackfin simulator conformance test for non-saturating halfword `ASHIFT` with negative-valued data and left-shift counts taken from half registers. Important symbols: `ASHIFT`, `.L/.H` lane selection, `imm32`, `CHECKREG`, `start`, `pass`; cases cover low/high source and destination halves, with counts `0`, `1`, `15`, and `16`. Dependencies/integration: relies on `testutils.inc` macros and `# mach: bfin`, and acts as an ISA-level regression for lane-local arithmetic-shift semantics. Risks/study notes: several `CHECKREG` lines are commented with “why fail”, so the file documents known hardware/simulator ambiguity around self-referential operands and sign/overflow behavior.
