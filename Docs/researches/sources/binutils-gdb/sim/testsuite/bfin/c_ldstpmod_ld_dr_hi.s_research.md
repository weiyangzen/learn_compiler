# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dr_hi.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dr_hi.s`
Purpose: tests halfword loads into the high half of data registers via `Rn.H = W [Pn]`. Important symbols: `CHECKREG` expects the loaded 16-bit value shifted into bits 31:16 with low half cleared, and bases span `P1/P2/P3/P4/P5/SP/FP`. Integration role: verifies partial-register write semantics rather than address arithmetic, using ordinary pointer dereference. Risks/study notes: because registers start cleared, this does not prove whether `Rn.H` preserves an existing low half; it only proves the loaded high half value.
