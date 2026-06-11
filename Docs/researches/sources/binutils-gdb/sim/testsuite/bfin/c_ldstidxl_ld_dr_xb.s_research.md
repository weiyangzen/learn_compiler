# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_xb.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_xb.s`
Purpose: indexed byte-load regression for sign-extending form `B [Pn + imm] (X)`. Important symbols: same address matrix style as the `(Z)` byte test, but expectations include negative 32-bit results such as `0xFFFFFFCF` and `0xFFFFFF99`. Integration role: isolates extension semantics while reusing indexed addressing stress cases across `P1/P2/P3/P4/P5/FP/SP`. Risks/study notes: many checked bytes are below `0x80` and therefore identical to zero-extension, so the real differentiators are the negative-valued cases.
