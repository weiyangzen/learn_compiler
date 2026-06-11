# Research: sources/bpf-next/lib/crypto/mpi/mpi-div.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-div.c`
Purpose: truncated and floored division/remainder for MPIs. Important symbols: `mpi_fdiv_r()` adjusts a truncated remainder into floor semantics, `mpi_tdiv_r()` is a wrapper, and `mpi_tdiv_qr()` is the main engine with fast single-limb divisor handling, normalization via `count_leading_zeros()`, and temporary markers for alias safety. Dependencies/integration: builds on `mpihelp_divmod_1()`, `mpihelp_mod_1()`, `mpihelp_divrem()`, `mpihelp_lshift()`, `mpihelp_rshift()`, and the macros from `longlong.h`. Risks/study notes: denominator normalization and overlap handling are the core invariants; the code aggressively reuses remainder storage and temporary limb buffers, so pointer alias cases are the first thing to trace.
