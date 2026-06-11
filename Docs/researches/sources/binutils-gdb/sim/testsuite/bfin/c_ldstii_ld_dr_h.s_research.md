# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_dr_h.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_dr_h.s`
Purpose: immediate-offset halfword-load test `W [Pn + const] (Z)` for direct addressing. Important symbols: broad base coverage (`P1/P2/P3/P4/P5/FP/SP`), zero-extension, and carefully chosen offsets that walk through the prepared patterns in ascending and descending ranges. Integration role: direct-address counterpart to the indexed halfword-load tests, focusing on immediate instruction forms rather than wider indexed encodings. Risks/study notes: this file is good for separating immediate-form decode bugs from generic address-generation bugs.
