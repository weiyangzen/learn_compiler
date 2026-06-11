# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-mul2.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-mul2.c`
- Purpose: fused multiply-add helper for one-limb times multi-limb accumulation.
- Important symbols/config: `mpihelp_addmul_1()` computes `res += s1 * s2_limb`, returning carry.
- Dependencies/integration: same MPI/`longlong.h` infrastructure as other helpers.
- Risks/study notes: carry propagation combines product carry and accumulation carry; this routine is a core building block for schoolbook multiplication.
