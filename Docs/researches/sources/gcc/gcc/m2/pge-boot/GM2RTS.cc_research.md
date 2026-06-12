# Research: sources/gcc/gcc/m2/pge-boot/GM2RTS.cc

## Purpose
This file implements the bootstrap runtime facade for GNU Modula-2. It largely delegates module-ordering work to `GM2Dependent`, exposes low-level error/termination behavior, and maps runtime check failures onto specific Modula-2 exceptions.

## Important APIs/data structures
- Global state: `ExitValue`, `isHalting`, `CallExit`, and `Initialized`.
- `ConstructModules`, `DeconstructModules`, `RegisterModule`, `RequestDependant`, and procedure-registration functions are thin wrappers over `GM2Dependent`.
- `Terminate`, `HALT`, `Halt`, `HaltC`, and `ErrorMessage` implement process termination and stderr diagnostics.
- `M2RTS_Length` provides a linear NUL-terminated string length scan.
- The exception helpers route specific runtime faults to `RTExceptions_Raise` with the appropriate `M2EXCEPTION_*` value.

## Control flow
- `CheckInitialized` lazily initializes termination behavior defaults before any constructor-driven use.
- Module lifecycle calls simply forward to `GM2Dependent`, preserving the runtime's single source of truth for ordering.
- `HALT` optionally records an exit code, prevents recursive halting from looping by detecting `isHalting`, runs registered termination procedures once, and then either exits with the configured code or calls `abort`.
- `Halt` and `HaltC` format user-facing diagnostics and terminate via `ErrorMessage` or `ErrorMessageC`.
- Exception-specific entry points do not terminate directly; they raise through `GRTExceptions`, allowing handlers to intercept them.

## Dependencies
- `Glibc.h` for `write`, `exit`, `abort`, and `strlen`
- `GNumberIO.h` and `GStrLib.h` for formatting and string comparisons
- `GASCII.h`, `GSYSTEM.h`, and `GStorage.h`
- `GRTExceptions.h`, `GM2EXCEPTION.h`, and `GM2Dependent.h`

## Integration points
- All generated runtime checks in compiled Modula-2 code can lower to the exception helper functions here.
- `GM2Dependent` provides actual module ordering, so this file is the compatibility layer rather than the dependency engine.
- Error reporters write directly to file descriptor 2, which makes this runtime usable before higher-level I/O subsystems are fully configured.

## Risks
- The module is globally stateful and not thread-safe.
- `HALT` has mixed semantics: with no explicit exit code it aborts after running termination procedures, but with an exit code it exits normally.
- Double `HALT` forces `exit(-1)`, which avoids recursion but can mask the original failure reason.
- The low-level write/format helpers ignore write results, so output failures are not surfaced.
- `M2RTS_Length` stops at the first NUL, so it is only valid for C-style strings, not arbitrary byte arrays despite the unbounded-array calling convention.

## Test/build signals
- This file is a key bootstrap seam because it mediates between generated code and lower-level runtime modules.
- The large family of exception raisers is a good target for mapping tests: each should raise the intended `M2EXCEPTION_*` enum.
- The lazy initialization path exists specifically for constructor-time use before `main`, so startup-order tests are important.
