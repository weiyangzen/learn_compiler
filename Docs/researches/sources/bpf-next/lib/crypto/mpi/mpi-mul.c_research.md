# Research: sources/bpf-next/lib/crypto/mpi/mpi-mul.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-mul.c`
Purpose: signed MPI multiplication and modular multiplication. Important symbols: `mpi_mul()` orders operands by limb count, handles aliasing by temporary limb buffers or detached output space, calls `mpihelp_mul()`, and sets `sign_product`; `mpi_mulm()` multiplies then reduces with `mpi_tdiv_r()`. Dependencies/integration: depends on limb alloc/assign helpers from `mpiutil.c` and multiplication engines from `mpih-mul.c`. Risks/study notes: destination/input overlap handling is the main complexity; `assign_wp` shows the split between writing into detached temporary storage versus resizing `w` in place.
