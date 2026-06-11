# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_type.h

Source group: `group-003241-90d907e4c2d4`
Grouped report: `Docs/researches/groups/group-003241-90d907e4c2d4_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_type.h`
- Purpose: foundational MPI scalar and pointer typedefs used by the rest of the headers.
- Important symbols/configuration: `U8`, `U16`, `U32`, and `U64` map to Linux `u8` and little-endian `__le*` types. `U64` is explicitly `aligned(4)`, which is ABI-relevant for packed protocol structs. Pointer aliases (`PU8`, `PU16`, `PU32`, `PU64`) are also provided.
- Dependencies: assumes Linux-style integer/endian typedefs are already available. It avoids redefining types if `MPI_TYPE_H` is already present.
- Integration role: every other header in this subset uses these aliases, so this file establishes that MPI fields are little-endian wire values, not native host-endian integers.
- Risks: the `__le16/__le32/__le64` types make endianness explicit, but misuse in arithmetic or comparisons is easy if callers forget conversion rules. The `aligned(4)` on `U64` can affect struct layout expectations across compilers and architectures.
- Study notes: this file is small but central. When reviewing any MPI struct, remember that field widths and endian types here are part of the protocol ABI, not style choices.
