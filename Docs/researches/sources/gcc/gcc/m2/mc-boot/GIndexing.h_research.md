# Research: sources/gcc/gcc/m2/mc-boot/GIndexing.h

## Purpose
`GIndexing.h` declares the opaque indexing container used throughout the GNU Modula-2 runtime for dynamic pointer tables.

## Important APIs/data structures
- Defines `Indexing_Index` as an opaque handle type.
- Declares the callback record `Indexing_IndexProcedure`, wrapping a `void (*)(void*)` function pointer.
- Declares creation, destruction, bounds, mutation, membership, deletion, append-if-missing, and iteration APIs.
- The interface exposes no internal layout for the backing container.

## Control flow
- The API shape implies a mutable sparse-to-dense pointer table with procedural iteration.
- Separate `DeleteIndice` and `RemoveIndiceFromIndex` entry points indicate both index-based and value-based removal paths are expected by consumers.

## Dependencies
- Includes `config.h`, `system.h`, `GSYSTEM.h`, and `<stdbool.h>`.
- Uses the generated `_Indexing_C` / `EXTERN` pattern.

## Integration points
- Runtime modules such as `GFIO` can include this header to manage opaque pointer maps without coupling to implementation details.
- The callback record layout is part of the ABI and must match generated procedure-record calls elsewhere in the runtime.

## Risks
- `Indexing_Index` being a `void*` keeps the ABI simple but removes compile-time type safety.
- The interface does not document ownership of stored pointers, leaving lifecycle management entirely to callers.

## Test/build signals
- Because the header exposes an opaque container, build failures typically surface as missing symbol/linkage issues rather than compile-time structure mismatches.
- The explicit callback-record type is a signal that interoperability with generated procedure values is a critical aspect of the build contract.
