# Research: sources/gcc/gcc/m2/gm2-libs-iso/Storage.def

## Purpose
`Storage` exists to facilities for dynamically allocating and deallocating storage.

## Important APIs/data structures
- Type layer: `StorageExceptions, StorageExceptions`.
- Procedure/API entry points: `ALLOCATE`, `DEALLOCATE`, `REALLOCATE`, `IsStorageException`, `StorageException`.
- Source comments highlight: `IsStorageException` Returns TRUE if the current coroutine is in the exceptional execution state because of the raising of an exception from StorageExceptions; otherwise returns FALSE.; `StorageException` If the current coroutine is in the exceptional execution state because of the raising of an exception from StorageExceptions, returns the corresponding enumeration value, and otherwise raises an exception..

## Control flow
- The interface is organized in source order around `ALLOCATE, DEALLOCATE, REALLOCATE, IsStorageException, StorageException`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `IsStorageException, StorageException` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `Storage` is near the bottom of the stack; other modules use it to reach storage, builtins, or linker/runtime services that ordinary library code should not reimplement.
- Its integration edges are visible in the imported types and modules: `SYSTEM`.
- External code binds to the interface through `ALLOCATE, DEALLOCATE, REALLOCATE, IsStorageException, StorageException` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- Opaque or underspecified types such as `StorageExceptions, StorageExceptions` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `Storage` and touches representative entry points such as `ALLOCATE, DEALLOCATE, REALLOCATE, IsStorageException, StorageException`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
