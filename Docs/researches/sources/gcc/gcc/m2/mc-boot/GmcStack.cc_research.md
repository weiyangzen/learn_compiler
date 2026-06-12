# Research: sources/gcc/gcc/m2/mc-boot/GmcStack.cc

## Purpose
`GmcStack.cc` implements a simple opaque stack of raw pointers on top of the generated `Indexing` container. It provides push/pop/replace/depth/access primitives for other mc-boot modules that need lightweight LIFO storage.

## Important APIs/Data Structures
- `mcStack__T1_r` contains an `Indexing_Index list` plus a manual `count`.
- Public APIs: `mcStack_init`, `mcStack_kill`, `mcStack_push`, `mcStack_pop`, `mcStack_replace`, `mcStack_depth`, and `mcStack_access`.
- The opaque public type is `mcStack_stack`.

## Control Flow
`mcStack_init` allocates the wrapper object and creates an index starting at logical position 1. `push` inserts at the low index when empty, otherwise at `high + 1`, then increments `count`. `pop` guards against underflow, fetches the highest element, deletes that index entry, decrements `count`, and returns the stored pointer. `access` is 1-based and halts if asked for index 0 or anything beyond `count`.

## Dependencies
The module depends on `GStorage` for allocation, `GIndexing` for the underlying dynamically-sized container, and `GM2RTS`/`Gmcrts` for fatal runtime halts and exception plumbing.

## Integration Points
This stack is a generic utility module. Because it stores `void *`, any phase can use it for AST nodes, formatting contexts, or other opaque pointers without template or type coupling.

## Risks
The API performs no ownership management for stored pointers; callers must free payloads themselves. Underflow and out-of-bounds access call `M2RTS_HALT`, so misuse aborts the process instead of surfacing an error. `replace` pops and discards the previous top value without returning it to the caller, which can leak ownership-sensitive payloads.

## Test/Build Signals
The generated `_M2_mcStack_init/_fini` hooks are empty. Useful verification signals are LIFO ordering tests, depth/access checks, and failure-path assertions around empty-pop and invalid-index access.
