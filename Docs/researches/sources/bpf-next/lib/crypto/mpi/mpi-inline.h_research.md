# Research: sources/bpf-next/lib/crypto/mpi/mpi-inline.h

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-inline.h`
Purpose: inline carry/borrow propagation helpers used by MPI arithmetic. Important symbols: `mpihelp_add_1()`, `mpihelp_add()`, `mpihelp_sub_1()`, and `mpihelp_sub()`; they operate on limb arrays and return final carry/borrow. Dependencies/integration: included from `mpi-internal.h` when `__GNUC__` is available, complementing out-of-line `*_n` helpers. Risks/study notes: alias handling is partial rather than general-purpose, implemented by checking `res_ptr != s1_ptr`; these helpers are hot-path code, so their carry logic is worth understanding before reading multiply/divide.
