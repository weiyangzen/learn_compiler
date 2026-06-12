# Research: sources/gcc/gcc/m2/pge-boot/GM2EXCEPTION.cc

## Purpose
This file implements the small adapter between the Modula-2 exception API and the lower-level runtime exception-block subsystem. It translates the current exception block state into the `M2EXCEPTION_M2Exceptions` enum and initializes a default exception block for the module.

## Important APIs/data structures
- `M2EXCEPTION_M2Exception` reads the current `RTExceptions_EHBlock`, extracts its stored exception number, and returns it as the language enum.
- `M2EXCEPTION_IsM2Exception` returns whether the current exception block number is anything other than `UINT_MAX`.
- `_M2_M2EXCEPTION_init` installs a fresh exception block by calling `RTExceptions_InitExceptionBlock` and `RTExceptions_SetExceptionBlock`.

## Control flow
- On module initialization, a new exception block becomes active.
- `M2Exception()` first fetches the active block, then branches on the block's stored number. If the block is not in the exceptional state (`UINT_MAX`), it raises an `exException` through `RTExceptions_Raise`; otherwise it returns the enum cast.
- `IsM2Exception()` performs the same read path but returns a boolean instead of raising.

## Dependencies
- `limits.h`
- `Gmcrts.h`
- `GSYSTEM.h`
- `GRTExceptions.h`

## Integration points
- `GRTExceptions` owns the actual exception block representation and storage.
- Callers expecting language-level exception state use this module as the narrow querying interface.
- Runtime-generated `_init` sequencing matters because this file changes the active exception block.

## Risks
- `M2Exception()` is not a pure query: if no exception is active it raises a new exception instead of returning a sentinel.
- Reinitializing the module would replace the active exception block, which could disconnect previously installed handlers if initialization order were wrong.
- The code assumes the runtime exception number and the `M2EXCEPTION_M2Exceptions` enum order stay exactly aligned.

## Test/build signals
- The implementation is intentionally thin, so failures here usually indicate a mismatch with `GRTExceptions` state semantics.
- The `_M2_M2EXCEPTION_init` hook is a strong signal that startup-order tests matter for exception behavior.
- The generated source uses hardcoded source locations in raised messages, which can help trace bootstrap-originated failures.
