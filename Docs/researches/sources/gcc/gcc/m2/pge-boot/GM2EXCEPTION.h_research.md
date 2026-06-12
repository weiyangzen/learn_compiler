# Research: sources/gcc/gcc/m2/pge-boot/GM2EXCEPTION.h

## Purpose
This header declares the bootstrap-visible enumeration of Modula-2 exception kinds and the query functions used to inspect whether the current execution context is in an exception state.

## Important APIs/data structures
- `M2EXCEPTION_M2Exceptions` enumerates the language/runtime exception categories such as `indexException`, `rangeException`, `invalidLocation`, and `exException`.
- `M2EXCEPTION_M2Exception()` returns the active exception enumeration.
- `M2EXCEPTION_IsM2Exception()` reports whether the current coroutine/program is in the exception state.

## Control flow
The interface is read-only. Client code queries whether an exception is active and then fetches the current exception number when appropriate. The implementation is expected to delegate to the runtime exception block machinery.

## Dependencies
- `stdbool.h`
- C/C++ ABI bridge macros

## Integration points
- `GM2RTS` and `GRTExceptions` provide the underlying exception state.
- Language-level exception handling code can use the enum values for dispatch or diagnostics.

## Risks
- The header documents no failure mode for `M2Exception()` when no exception is active; callers need to rely on implementation behavior.
- The enum values are part of the runtime ABI, so reordering would break mappings from `GRTExceptions` and `GM2RTS`.

## Test/build signals
- The header is generated from `M2EXCEPTION.def`, which signals the enum order is compiler- and runtime-coupled.
- The tiny API surface implies tests should focus on enum stability and current-state query semantics rather than data-structure behavior.
