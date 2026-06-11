# Research: sources/bpf-next/include/linux/mpi.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mpi.h`
- Kernel multi-precision integer API derived from GnuPG/GMP-style code, used for cryptographic big-number arithmetic and serialization.
- Important symbols: opaque-ish `MPI` (`struct gcry_mpi *`), limb sizing macros, allocation/copy APIs, raw/scatterlist encoding APIs, and arithmetic helpers like `mpi_powm()`, `mpi_mod()`, `mpi_mulm()`.
- Integration role: crypto and key-handling code can operate on large integers without embedding a separate bignum implementation.
- Risks/study notes: the struct exposes allocation flags and limb pointers, so callers can misuse internals if they bypass helpers. Size/bit-count metadata (`alloced`, `nlimbs`, `nbits`) must stay coherent for serialization and arithmetic.
