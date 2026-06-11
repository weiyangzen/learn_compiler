# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_type.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_type.h`
- Purpose: foundational type header for the whole MPI header set.
- Important symbols: `MPI_POINTER`, signed/unsigned aliases `S8/U8/S16/U16/S32/U32`, manual two-word `S64`/`U64` structs, and pointer typedefs `PS8`..`PU64`.
- Dependencies: assumes `int32_t` and `u_int32_t` are already available from prior includes; that requirement is not satisfied in this file itself.
- Integration role: every other header here depends on these typedefs for stable on-wire field widths and the optional pointer-qualifier abstraction.
- Risks: `U64`/`S64` are structs, not native 64-bit integers, which is easy to misuse in arithmetic or layout assumptions. Use of `u_int32_t` is non-standard compared with `uint32_t`, so portability depends on upstream headers/platform typedefs.
- Study notes: this file explains why many protocol structs model 64-bit quantities as `{ Low, High }` pairs. `MPI_POINTER` exists for old near/far-pointer environments but now mainly preserves source compatibility.
