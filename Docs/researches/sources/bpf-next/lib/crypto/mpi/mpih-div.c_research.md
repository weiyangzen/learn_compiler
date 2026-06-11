# Research: sources/bpf-next/lib/crypto/mpi/mpih-div.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpih-div.c`
Purpose: limb-level division and modulus kernels. Important symbols: `mpihelp_mod_1()`, `mpihelp_divrem()`, and `mpihelp_divmod_1()` implement normalized division, pre-inversion optimization via `UDIV_QRNND_PREINV`, and special cases for divisor sizes 1 and 2 before the generic long-division path. Dependencies/integration: heavily coupled to `longlong.h` macros and `mpi-internal.h` normalization/copy helpers; this is the backend for `mpi-div.c` and also used in modular reduction and exponentiation. Risks/study notes: normalization requirements are strict, quotient/remainder storage overlap rules matter, and performance behavior depends on `UMUL_TIME`/`UDIV_TIME`, so arch macro selection upstream directly affects this file.
