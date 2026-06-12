# Research: sources/gcc/gcc/m2/pge-boot/GIndexing.cc

## Purpose
`GIndexing.cc` implements a dynamic, low-bound-indexed array of `void *` entries for the generated GNU Modula-2 runtime. It acts as a generic resizable pointer table and is used elsewhere in this subset as infrastructure, most notably by `GFIO.cc` for file descriptor bookkeeping.

## Important APIs/Data Structures
- Public constructor/configuration APIs: `Indexing_InitIndexTuned`, `Indexing_InitIndex`, `Indexing_KillIndex`, `Indexing_DebugIndex`.
- Public query/update APIs: `Indexing_InBounds`, `Indexing_HighIndice`, `Indexing_LowIndice`, `Indexing_PutIndice`, `Indexing_GetIndice`, `Indexing_DeleteIndice`, `Indexing_IsEmpty`.
- Public search/collection helpers: `Indexing_IsIndiceInIndex`, `Indexing_RemoveIndiceFromIndex`, `Indexing_IncludeIndiceIntoIndex`, `Indexing_ForeachIndiceInIndexDo`, `Indexing_FindIndice`.
- Internal representation is `Indexing__T2`, which stores:
  - `ArrayStart` and `ArraySize` for the backing memory block,
  - `Used`, `Low`, and `High` for logical occupancy/bounds,
  - `Debug` and `Map` for optional consistency checking,
  - `GrowFactor` for resize policy.
- Function callback type `Indexing_IndexProcedure` wraps a `void (*)(void *)`.

## Control Flow
- `InitIndexTuned` allocates the index record, allocates an initial pointer array sized as `minsize * sizeof(void *)`, zero-fills it, and sets tuning metadata. `InitIndex` applies fixed defaults (`MinSize`, `DefaultGrowFactor`).
- `PutIndice` is the central mutation path. If the target index is above current bounds, it repeatedly multiplies `ArraySize` by `GrowFactor` until the slot fits, reallocates, zero-fills the newly added region, updates `High`, stores the pointer, and increments `Used`.
- `GetIndice` validates bounds, computes the byte offset from `Low`, and returns the stored pointer. In debug mode it also checks a small bitmap for consistency on low-numbered indices.
- `DeleteIndice` removes an element by `memmove`-ing higher entries down one slot, then decrementing `High` and `Used`.
- `RemoveIndiceFromIndex` performs a linear scan and delegates to `DeleteIndice` for matches.
- `IncludeIndiceIntoIndex` avoids duplicates by scanning first, then appending at `Low` or `High + 1`.
- `ForeachIndiceInIndexDo` iterates from `Low` through `High` and invokes the supplied callback for each slot value.
- Module init/fini hooks exist but are empty.

## Dependencies
- Direct includes are `GIndexing.h`, `Glibc.h`, `GStorage.h`, `GSYSTEM.h`, and `GM2RTS.h`.
- Allocation and reallocation use `Storage_ALLOCATE`, `Storage_REALLOCATE`, and `Storage_DEALLOCATE`.
- Bulk memory operations use `libc_memset` and `libc_memmove`.
- Fatal misuse paths call `M2RTS_HALT`.

## Integration Points
- `GIndexing.h` is the public contract.
- `GFIO.cc` depends on this module to map `FIO_File` integer handles to allocated `FIO_fds` records, making `GIndexing.cc` core infrastructure for the buffered I/O layer.
- Any other generated runtime code needing a sparse or growing pointer table can reuse this module through the opaque `Indexing_Index` handle.

## Risks
- `Used` is incremented on every `PutIndice` call, even when overwriting an existing slot. That means `Used` tracks writes more than true non-null occupancy, and `IsEmpty` can become misleading after overwrites.
- `DeleteIndice` physically compacts the array and decrements `High`, so stored logical indices are not stable after deletion.
- `FindIndice` returns `0` on “not found,” which is ambiguous when `Low` is also `0`.
- Bounds violations and null-index access halt the process rather than reporting recoverable errors.
- The debug bitmap only covers indices `< 32`, so it is a partial consistency check rather than full validation.

## Test/Build Signals
- The banner says the file is generated from `Indexing.mod`, so regeneration controls the source of truth.
- Empty `_M2_Indexing_init` / `_M2_Indexing_fini` hooks show it participates in the same module ABI even though it has no startup work.
- The presence of tuning parameters (`minsize`, `growfactor`) and debug mode indicates this is intended as reusable runtime infrastructure rather than a single-purpose container.
