# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_p_mm.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_p_mm.s`
Purpose: validates pre-decrement pointer stores `[Pn --] = Preg/Rreg` and matching `[Pn --]` loads. Important symbols/configuration: aggressive register initialization (`INIT_I_REGS`, `init_b_regs`, `init_l_regs`, `init_m_regs`), shadowing of `P3`/`SP` through `I0/I2/I1/I3`, and `loadsym ... , 0x18` so decrements walk backward through initialized windows. Integration role: exercises decrement semantics on `P4`, `FP`, and `SP`, including mixed pointer/data sources and consumers. Risks/study notes: correctness depends on preserving `P3` and `SP` around `loadsym`; the test samples only the touched slots, so broader stack/pointer side effects are not observed.
