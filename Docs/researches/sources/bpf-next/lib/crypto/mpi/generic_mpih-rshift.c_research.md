# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-rshift.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-rshift.c`
- Purpose: right-shift helper for MPI limb arrays by a sub-limb bit count.
- Important symbols/config: `mpihelp_rshift()` returns bits shifted out of the low end.
- Dependencies/integration: uses MPI internal limb sizing macros.
- Risks/study notes: in-place contract is opposite of lshift: `wp <= up`. The function pre-decrements `wp`, which is easy to misread during maintenance.
