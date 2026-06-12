# Research: sources/gcc/gcc/m2/mc-boot/GM2RTS.h

## Purpose
`GM2RTS.h` is the exported C ABI for the Modula-2 runtime services implemented in `GM2RTS.cc`. It is the contract other generated runtime modules include when they need module lifecycle management, termination handling, or runtime exception entry points.

## Important APIs/Data Structures
The header defines `PROC` when absent and introduces `M2RTS_ArgCVEnvP`, a wrapper around ctor/dtor callbacks shaped like `(int, void *, void *)`. It declares module graph APIs, initial/termination procedure registration APIs, `M2RTS_HALT`/`M2RTS_Halt`/`M2RTS_ErrorMessage`, `M2RTS_Length`, and a large family of `*Exception` routines marked `noreturn`.

## Control Flow
There is no executable logic here. The control-flow implication is that callers treat these declarations as process-wide runtime services, especially `ConstructModules`/`DeconstructModules` and the exception-raising helpers.

## Dependencies
The interface pulls in `GSYSTEM.h` and the common generated runtime preamble (`config.h`, `system.h`, `stdbool.h`, `PROC` support). It intentionally uses raw `void *` for module names, library names, argv, and envp to match the generated Modula-2/C interop layer.

## Integration Points
Modules such as `GStdIO.cc` and `GNumberIO.cc` depend on this header for fatal error handling. Generated program startup code also uses these declarations to hand application module metadata into the runtime.

## Risks
The ABI is intentionally weakly typed. Many arguments are `void *`, so misuse is easy and only caught at runtime. The large list of `noreturn` exception helpers also bakes in a stable exception taxonomy that must stay aligned with `GM2EXCEPTION`.

## Test/Build Signals
This header is auto-generated and guarded by `_M2RTS_H`. Build success depends on every translation unit seeing the same `PROC` and callback layout, so ABI drift would surface as link or runtime-call mismatches rather than compile-time type errors.
