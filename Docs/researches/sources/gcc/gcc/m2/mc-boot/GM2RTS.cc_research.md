# Research: sources/gcc/gcc/m2/mc-boot/GM2RTS.cc

## Purpose
`GM2RTS.cc` is the central GNU Modula-2 runtime shim in this subset. It exposes module construction/destruction entry points, HALT/error behavior, runtime `LENGTH`, and a family of helpers that map language-level failures onto the exception subsystem.

## Important APIs/Data Structures
Exports include `M2RTS_ConstructModules`, `M2RTS_DeconstructModules`, `M2RTS_RegisterModule`, `M2RTS_RequestDependant`, `M2RTS_HALT`, `M2RTS_ErrorMessage`, `M2RTS_Length`, and many `*Exception` wrappers. Internal state is four globals: `ExitValue`, `isHalting`, `CallExit`, and `Initialized`. The `M2RTS_ArgCVEnvP` callback wrapper is used when forwarding module ctor/dtor callbacks into `M2Dependent`.

## Control Flow
Most constructor/termination APIs are thin forwards into `M2Dependent`. `CheckInitialized` lazily seeds global halt state before `_M2_M2RTS_init` is guaranteed to run, which matters because module constructors can call into this file early. `M2RTS_HALT` records an exit code if present, guards against recursive HALT, runs termination procedures, then either `exit`s or `abort`s. `M2RTS_ErrorMessage` and `ErrorMessageC` synchronously write `file:line[:function]` diagnostics to stderr. Each language exception helper calls `RTExceptions_Raise` with the corresponding `M2EXCEPTION_*` enum.

## Dependencies
This file depends on `Glibc`, `GNumberIO`, `GStrLib`, `GSYSTEM`, `GASCII`, `GStorage`, `GRTExceptions`, `GM2EXCEPTION`, and `GM2Dependent`. In practice, `Glibc` provides raw process termination and `M2Dependent` owns module ordering.

## Integration Points
Other runtime modules call `M2RTS_HALT` for fatal stack/allocator errors and use the exception wrappers generated into compiled Modula-2 code. Startup and shutdown integration are delegated to `M2Dependent`, so this file is the public façade while dependency-resolution logic lives elsewhere.

## Risks
State is process-global and unsynchronized, so concurrent use would race. `M2RTS_HALT` can bypass normal buffered cleanup by calling raw `abort`. The mapping helpers collapse many different language failures onto a small exception-enum set, which can reduce diagnostic precision. Error output uses direct `write`, so formatting is simple but intentionally low level.

## Test/Build Signals
The file is auto-generated from `M2RTS.mod` and exposes `_M2_M2RTS_init`/`_M2_M2RTS_fini`, which are the build-time registration hooks expected by the module loader. Successful linkage requires `M2Dependent`, `RTExceptions`, and the `M2EXCEPTION` enum definitions.
