# Research: sources/bpf-next/lib/crypto/mpi/mpi-bit.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-bit.c`
Purpose: MPI normalization, bit counting/testing/setting, and right shift. Important symbols: `mpi_normalize()`, `mpi_get_nbits()` using `count_leading_zeros()`, `mpi_test_bit()`, `mpi_set_bit()`, and `mpi_rshift()` with in-place and copy paths. Dependencies/integration: uses `BITS_PER_MPI_LIMB`, `mpihelp_rshift()`, `RESIZE_IF_NEEDED`, and `MPN_NORMALIZE`; exported helpers support higher-level arithmetic and encoding. Risks/study notes: `mpihelp_rshift()` is explicitly avoided for `nbits == 0`, so that branch matters; in-place shift logic manually compacts limbs and then normalizes.
