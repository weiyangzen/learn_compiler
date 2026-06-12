# Research: sources/gcc/gcc/m2/mc-boot/GIndexing.cc

## Purpose
`GIndexing.cc` implements a dynamic array of pointers used as a simple runtime indexing container. It provides growable storage keyed by unsigned indices and is used by other runtime modules, notably `GFIO`, to map handles to heap objects.

## Important APIs/data structures
- Exported APIs include creation and teardown (`Indexing_InitIndex`, `Indexing_KillIndex`), bounds queries (`Indexing_InBounds`, `Indexing_HighIndice`, `Indexing_LowIndice`), mutation/access (`Indexing_PutIndice`, `Indexing_GetIndice`, `Indexing_DeleteIndice`), set-like helpers (`Indexing_IsIndiceInIndex`, `Indexing_RemoveIndiceFromIndex`, `Indexing_IncludeIndiceIntoIndex`), iteration (`Indexing_ForeachIndiceInIndexDo`), and debug enablement (`Indexing_DebugIndex`).
- The internal `Indexing__T2` record stores the backing pointer array, byte size, low/high bounds, used count, a debug flag, and a 32-bit debug map.
- `Indexing_Index` is public as an opaque `void*`, while the implementation treats it as `Indexing__T2*`.

## Control flow
- `Indexing_InitIndex` allocates the container and an initial zeroed backing block of `MinSize` bytes.
- `Indexing_PutIndice` is the central mutator. It checks bounds, grows the backing allocation by doubling until the target slot fits, zero-initializes the newly added tail region, updates `High`, writes the pointer, and bumps bookkeeping.
- `Indexing_GetIndice` validates bounds, computes the slot address manually, and optionally checks the debug bitmap for inconsistency before returning the stored pointer.
- Removal support comes in two forms: `Indexing_DeleteIndice` physically compacts the array with `memmove`, while `Indexing_RemoveIndiceFromIndex` scans for matching pointers and delegates deletions.
- `Indexing_IncludeIndiceIntoIndex` implements append-if-missing behavior using `Used`, `LowIndice`, and `HighIndice`.
- Iteration is linear from low to high and calls a procedure record for each stored entry.

## Dependencies
- `GStorage` handles allocation, reallocation, and deallocation.
- `Glibc` supplies `memset` and `memmove`.
- `GM2RTS` is used to halt on invalid bounds or impossible states.
- `GmcDebug` contributes the `mcDebug_assert` used during iteration/debug checks.

## Integration points
- `GFIO.cc` uses `Indexing_Index` as the descriptor table for `FIO_File` handles.
- The procedure-record callback pattern matches the calling conventions used across other generated Modula-2 runtime modules.
- Opaque-handle exposure allows other modules to depend on this container without sharing the concrete struct layout.

## Risks
- `Indexing_PutIndice` increments `Used` even when overwriting an existing slot, so `Used` is not a strict count of non-NULL occupied entries.
- `Indexing_DeleteIndice` compacts elements but does not clear the old tail slot explicitly; correctness depends on `High` shrinking and callers respecting bounds.
- Bounds violations call `M2RTS_HALT` rather than returning errors, so misuse is fatal.
- The container is unsynchronized and pointer-typed only; there is no ownership or lifetime enforcement for stored objects.

## Test/build signals
- The implementation is standalone enough for targeted tests around resizing, low-bound handling, deletion compaction, and duplicate inclusion behavior.
- Empty init/fini hooks indicate there is no module state beyond allocated instances, which reduces startup complexity but pushes correctness onto API-level tests.
