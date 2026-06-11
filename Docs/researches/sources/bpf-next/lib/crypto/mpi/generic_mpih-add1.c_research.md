# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-add1.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-add1.c`
- Purpose: limb-wise addition helper for equal-sized MPI arrays.
- Important symbols/config: `mpihelp_add_n()` adds `s1_ptr` and `s2_ptr` into `res_ptr`, returning final carry.
- Dependencies/integration: uses `mpi_ptr_t`, `mpi_size_t`, `mpi_limb_t` from `mpi-internal.h`.
- Risks/study notes: negative-index loop style is classic GMP-derived optimization and can look surprising. Overlap assumptions are implicit in low-level callers.
