# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-lshift.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-lshift.c`
- Purpose: left-shift helper for MPI limb arrays by a nonzero bit count smaller than one limb.
- Important symbols/config: `mpihelp_lshift()` shifts `usize` limbs, returns bits shifted out of the high end.
- Dependencies/integration: relies on `BITS_PER_MPI_LIMB` and MPI internal types.
- Risks/study notes: contract requires `wp >= up` for in-place use because the loop writes from high to low. The code increments `wp` before writing, so pointer arithmetic deserves attention when auditing.
