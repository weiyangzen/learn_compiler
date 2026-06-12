# Research: sources/gcc/gcc/ada/raise.c

## Purpose
`raise.c` holds small exception-support routines shared across GNAT exception mechanisms, most notably default process termination after an unhandled Ada exception.

## Important APIs/data structures
- Exported `__gnat_unhandled_terminate(void)`.
- Non-runtime-build stub `__gnat_backtrace(...)`, which returns zero when the compiler-side build does not provide traceback support.

## Control flow
`__gnat_unhandled_terminate` is intentionally simple: after Ada-side unhandled-exception processing has finalized the runtime and printed diagnostics, this function performs the final OS exit through `__gnat_os_exit(1)`. The optional `__gnat_backtrace` stub is a no-op compatibility implementation.

## Dependencies
- Includes `runtime.h` in runtime builds or `config.h`/`system.h` in non-runtime builds.
- Uses `adaint.h` for `__gnat_os_exit`.
- Shares declarations from `raise.h`.

## Integration points
- Called as the terminal step of Ada unhandled-exception processing.
- Provides a fallback traceback symbol when building non-runtime GNAT tools.

## Risks
- The implementation is intentionally minimal, so any target needing special post-exception shutdown must override elsewhere.
- The non-runtime backtrace stub can hide missing traceback support unless higher layers check for zero frames.

## Test/build signals
- Build signal is successful compilation in both `IN_RTS` and non-`IN_RTS` modes.
- Runtime signal is correct process termination path for unhandled exceptions.
