# Research: sources/gcc/gcc/m2/gm2-gcc/init.def

## Purpose
`init.def` is the Modula-2 declaration module for the front-end initialization bridge implemented in `init.cc`. It exposes one global startup routine and one per-file compilation setup routine.

## Important APIs/Data Structures
- `FrontEndInit`.
- `PerCompilationInit(filename: ConstCharStar)`.
- Depends on `CDataTypes.ConstCharStar` for the filename parameter.

## Control Flow
The interface suggests a two-phase lifecycle:
1. Call `FrontEndInit` once for process-wide runtime/front-end setup.
2. Call `PerCompilationInit` for each file to reset or initialize compilation-local subsystems and launch compilation.

## Dependencies
- Depends on `CDataTypes`.
- The implementation is provided by a C bridge (`FOR "C"`), not Modula-2 code in this file.

## Integration Points
- Used by Modula-2-facing code that needs to trigger the GCC/GM2 initialization pipeline.
- Mirrors the split seen in `init.cc` between persistent and per-compilation state.

## Risks
- The interface does not encode ordering requirements, so callers must know to invoke `FrontEndInit` before `PerCompilationInit`.
- Filename is a raw foreign pointer type, so nullability and encoding expectations are external.

## Test/Build Signals
- Build compatibility with `init.cc` and `init.h` is the main signal.
- Runtime validation should ensure repeated per-compilation calls behave correctly after a single global initialization.
