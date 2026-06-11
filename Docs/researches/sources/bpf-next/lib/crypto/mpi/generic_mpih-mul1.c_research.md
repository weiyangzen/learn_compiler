# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-mul1.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-mul1.c`
- Purpose: multiply an MPI array by a single limb.
- Important symbols/config: `mpihelp_mul_1()` uses `umul_ppmm()` to produce low/high halves and returns the carry limb.
- Dependencies/integration: depends on `longlong.h` for portable wide multiplication macros.
- Risks/study notes: another negative-index loop. Callers must provision one extra result limb for the returned carry.
