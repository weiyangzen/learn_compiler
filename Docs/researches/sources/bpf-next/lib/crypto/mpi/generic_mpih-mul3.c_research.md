# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-mul3.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-mul3.c`
- Purpose: fused multiply-subtract helper for one-limb times multi-limb accumulation.
- Important symbols/config: `mpihelp_submul_1()` computes `res -= s1 * s2_limb`, returning borrow/carry.
- Dependencies/integration: parallel to `mpihelp_addmul_1()`, used in division/reduction style code.
- Risks/study notes: subtraction overflow is tracked with `prod_low > x`; callers need to interpret the returned limb as borrow propagation.
