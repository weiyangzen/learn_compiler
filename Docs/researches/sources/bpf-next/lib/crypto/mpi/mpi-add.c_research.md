# Research: sources/bpf-next/lib/crypto/mpi/mpi-add.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-add.c`
Purpose: signed MPI addition/subtraction plus modular wrappers. Important symbols: `mpi_add()` normalizes operand ordering by limb count, handles sign combinations via `mpihelp_add`, `mpihelp_sub`, `mpihelp_sub_n`, and exports `mpi_addm()`/`mpi_subm()` as add/sub followed by `mpi_mod()`. Dependencies/integration: depends on `mpi-internal.h` helpers and alias-safe `RESIZE_IF_NEEDED`; `mpi_sub()` implements subtraction by copying `v`, flipping `sign`, then reusing `mpi_add()`. Risks/study notes: correctness hinges on post-realloc pointer refresh because `w` may alias `u` or `v`; `mpi_sub()` incurs allocation/copy overhead and can fail with `-ENOMEM`.
