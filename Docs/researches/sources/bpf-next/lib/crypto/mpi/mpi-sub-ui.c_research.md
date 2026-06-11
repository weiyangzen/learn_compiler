# Research: sources/bpf-next/lib/crypto/mpi/mpi-sub-ui.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-sub-ui.c`
Purpose: subtract an unsigned long from an MPI. Important symbols: `mpi_sub_ui()` handles zero input, negative `u` as an addition case, and positive `u` via either direct single-limb compare or `mpihelp_sub_1()`, then normalizes. Dependencies/integration: small API convenience layer over inline limb helpers and `mpi_resize()`. Risks/study notes: sign semantics are easy to miss: if `u` is negative, subtracting `vval` increases magnitude and keeps `sign = 1`; if `u` is a smaller positive single-limb value, result becomes negative.
