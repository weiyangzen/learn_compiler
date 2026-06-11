# Research: sources/bpf-next/lib/crypto/mpi/mpi-cmp.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-cmp.c`
Purpose: compare MPI values against an unsigned long or another MPI with sign awareness. Important symbols: `mpi_cmp_ui()` special-cases zero, negativity, and single-limb values; `mpi_cmp()` normalizes both operands, compares signs, limb counts, then delegates to `mpihelp_cmp()`. Dependencies/integration: relies on `mpi_normalize()` from `mpi-bit.c` and raw limb comparison helper from `mpih-cmp.c`. Risks/study notes: comparisons assume normalized top limbs; size-based return values in `mpi_cmp()` are sign-sensitive and only safe because limb counts are normalized first.
