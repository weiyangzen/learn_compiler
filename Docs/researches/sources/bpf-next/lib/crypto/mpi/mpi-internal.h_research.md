# Research: sources/bpf-next/lib/crypto/mpi/mpi-internal.h

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpi-internal.h`
Purpose: central private header for the MPI subsystem. Important symbols/config: typedefs (`mpi_ptr_t`, `mpi_size_t`), memory/resize helper `RESIZE_IF_NEEDED`, limb macros (`MPN_COPY`, `MPN_ZERO`, `MPN_NORMALIZE`), `KARATSUBA_THRESHOLD`, `UDIV_QRNND_PREINV`, and prototypes for all arithmetic helpers. Dependencies/integration: bridges Linux kernel headers with MPI internals and defines the type/config contract consumed by `longlong.h`; includes `mpi-inline.h` under GCC. Risks/study notes: this header encodes most subsystem invariants, especially limb width, thresholding, and division pre-inversion assumptions; studying it first gives the vocabulary for all other MPI files.
