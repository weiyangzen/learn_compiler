# Research: sources/bpf-next/lib/crypto/mpi/mpi-pow.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-pow.c`
Purpose: modular exponentiation `res = base ^ exp mod mod`. Important symbols: `mpi_powm()` normalizes the modulus, optionally reduces the base, then runs square-and-multiply over exponent bits using alternating buffers `rp`/`xp`, Karatsuba-aware squaring/multiplication, and a final correction for negative bases with odd exponents. Dependencies/integration: ties together almost every MPI helper path: shifts, divrem, compare/subtract, `mpih_sqr_n*`, `mpihelp_mul[_karatsuba_case]`, and `cond_resched()`. Risks/study notes: this is the highest-value MPI algorithm to study after the basics; key invariants are normalized modulus, alternating work buffers to avoid copies, and final undo of the temporary modulus left shift.
