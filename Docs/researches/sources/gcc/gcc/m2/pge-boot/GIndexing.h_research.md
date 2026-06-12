# Research: sources/gcc/gcc/m2/pge-boot/GIndexing.h

## Purpose
`GIndexing.h` declares the public interface for a dynamically growing pointer index with configurable low bound and growth policy. It is the ABI surface implemented by `GIndexing.cc` and reused by other runtime modules in this subset.

## Important APIs/Data Structures
- The public opaque handle type is `Indexing_Index`, declared as `void *`.
- Callback support is declared through `Indexing_IndexProcedure_t` and wrapper struct `Indexing_IndexProcedure_p`.
- Construction/configuration APIs: `Indexing_InitIndexTuned`, `Indexing_InitIndex`, `Indexing_KillIndex`, `Indexing_DebugIndex`.
- Bounds/query APIs: `Indexing_InBounds`, `Indexing_HighIndice`, `Indexing_LowIndice`, `Indexing_IsEmpty`, `Indexing_FindIndice`.
- Mutation/iteration APIs: `Indexing_PutIndice`, `Indexing_GetIndice`, `Indexing_IsIndiceInIndex`, `Indexing_RemoveIndiceFromIndex`, `Indexing_DeleteIndice`, `Indexing_IncludeIndiceIntoIndex`, `Indexing_ForeachIndiceInIndexDo`.
- The header includes both `config.h` and `system.h` in addition to `GSYSTEM.h`, which is broader than several sibling headers and suggests close integration with GCC runtime configuration.

## Control Flow
- Interface-level usage is: initialize an index with a chosen low bound -> put/get or include/remove pointer slots -> optionally iterate with a callback -> destroy the index.
- `InitIndexTuned` is the extensibility point for callers that need custom initial capacity or resize growth.
- `DeleteIndice` and `RemoveIndiceFromIndex` imply ordered compaction semantics rather than sparse tombstones, which affects how callers should reason about stable positions.

## Dependencies
- The header depends on `config.h`, `system.h`, `<stdbool.h>`, and `GSYSTEM.h`.
- C/C++ linkage is handled with `extern "C"` and `_Indexing_C` / `EXTERN`.
- The callback ABI uses raw `void *`, keeping the container generic but type-unsafe.

## Integration Points
- `GIndexing.cc` is the implementation corresponding to this contract.
- `GFIO.cc` uses this API as its descriptor table, which is the clearest integration point in the listed subset.
- Other generated runtime modules can use the same opaque handle to maintain extensible pointer registries without depending on the internal array layout.

## Risks
- The API is generic and untyped, so all payload type safety is pushed to callers.
- Search and “not found” semantics rely on integer return values, which can be ambiguous when low bounds overlap sentinel values.
- The contract does not expose whether deletions preserve indices or compact the array; callers need the implementation to know that detail.
- The callback iterator has no filtering or null-suppression contract in the header, so behavior depends on how the index has been populated.

## Test/Build Signals
- The file is generated from `Indexing.def`, which means the API is generator-defined.
- Its inclusion of GCC configuration headers is a build signal that this module is intended to compile inside the GCC tree rather than as a standalone utility.
- Link-time verification in this subset depends on `GIndexing.cc` plus the storage/runtime support headers it includes.
