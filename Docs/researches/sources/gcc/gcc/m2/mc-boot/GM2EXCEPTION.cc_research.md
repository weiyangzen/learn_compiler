# Research: sources/gcc/gcc/m2/mc-boot/GM2EXCEPTION.cc

## Purpose
`GM2EXCEPTION.cc` implements two small runtime helpers around the Modula-2 exception state: one returns the current Modula-2 exception enumeration and the other tells whether the current execution context is exceptional.

## Important APIs/data structures
- Exports `M2EXCEPTION_M2Exception` and `M2EXCEPTION_IsM2Exception`.
- Relies on `RTExceptions_EHBlock` from `GRTExceptions.h` as the underlying exception-context handle.
- Uses the `M2EXCEPTION_M2Exceptions` enum declared in the header to map runtime exception numbers back to named Modula-2 exception categories.

## Control flow
- `_M2_M2EXCEPTION_init` installs a fresh exception block by calling `RTExceptions_InitExceptionBlock` and storing it with `RTExceptions_SetExceptionBlock`.
- `M2EXCEPTION_M2Exception` fetches the current exception block and extracts its numeric code. If the code is `UINT_MAX`, the current coroutine is not in exceptional state, so the function raises `exException` through `RTExceptions_Raise`; otherwise it casts the code to `M2EXCEPTION_M2Exceptions` and returns it.
- `M2EXCEPTION_IsM2Exception` performs the same exception-block lookup but returns a boolean indicating whether the stored exception number differs from `UINT_MAX`.
- `_M2_M2EXCEPTION_fini` is empty.

## Dependencies
- `GRTExceptions` provides exception-block initialization, lookup, numeric extraction, and raising.
- `GSYSTEM` is included as part of the generated runtime environment.

## Integration points
- This file is a narrow adapter between generic runtime exception bookkeeping and the Modula-2-facing `M2EXCEPTION` API.
- Code that wants to introspect current exception state without directly depending on `RTExceptions` uses these wrappers.

## Risks
- `M2EXCEPTION_M2Exception` raises an exception when no current exception exists, so it is not a harmless accessor; callers must use `M2EXCEPTION_IsM2Exception` first if absence is expected.
- The cast from runtime numeric code to enum assumes the `RTExceptions` numbering stays aligned with `M2EXCEPTION_M2Exceptions`.
- Exception state is implicitly coroutine- or execution-context-scoped via `RTExceptions`; misuse across contexts would be subtle.

## Test/build signals
- The explicit init hook that seeds the exception block is a concrete startup dependency for any code using this module.
- Given the small surface area, meaningful tests would focus on the two-state behavior: no exception present versus a current exception with a known numeric code.
