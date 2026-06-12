# Research: sources/gcc/gcc/m2/pge-boot/GUnixArgs.h

## Purpose
This header declares the runtime API for retrieving captured process arguments and environment pointers. It gives gm2 code a minimal Unix process-context surface.

## Important APIs/Data Structures
The exports are `UnixArgs_GetArgC`, `UnixArgs_GetArgV`, and `UnixArgs_GetEnvV`. The pointer-returning accessors are typed as `void *` in the header even though the implementation returns `char **`.

## Control Flow
The usage model is simple: after runtime startup has recorded process state, callers query these accessors whenever they need argument or environment information. There is no exposed mutation API.

## Dependencies
The header depends on `stdbool.h` and the standard generated linkage macros. It does not expose the underlying `char **` representation directly.

## Integration Points
This header matches the implementation in `GUnixArgs.cc`, which stores the process values during gm2 runtime initialization. The loose `void *` typing is likely chosen for Modula-2 interop convenience.

## Risks
The header’s `void *` typing hides the true pointer shape and can encourage incorrect casting on the consumer side. It also does not document initialization order, which matters because the stored globals are only populated once the runtime calls the module init hook.

## Test/Build Signals
Header compatibility matters for C and Modula-2 callers that cast the returned pointers. Runtime tests should verify correct values after initialization and consistent behavior when no environment entries are present.
