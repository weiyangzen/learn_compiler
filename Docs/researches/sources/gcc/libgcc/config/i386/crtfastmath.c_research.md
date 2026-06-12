# Research: sources/gcc/libgcc/config/i386/crtfastmath.c

## Purpose
Implements the x86 startup constructor used by fast-math crt objects to enable flush-to-zero and, where available, denormals-are-zero in MXCSR.

## Important APIs/Data Structures
- A constructor sets the desired MXCSR bits early in process startup.
- On 32-bit x86 a helper checks CPU features and may inspect FXSAVE state to learn whether DAZ is supported.

## Control Flow
At startup the constructor checks whether SSE is available on 32-bit targets, probes DAZ capability when needed, and then rewrites MXCSR to enable the fast-math denormal-handling mode. The x86-64 path can skip most probing because SSE support is assumed.

## Dependencies
Depends on CPUID support, MXCSR access builtins, and constructor ordering in the crt path.

## Integration Points
This object is linked into fast-math startup sequences so later user code runs with the intended floating-point environment.

## Risks
The constructor changes process-wide floating-point behavior, so it can surprise code expecting strict IEEE denormal handling.

## Test/Build Signals
Build signal is creation of the dedicated fast-math crt object. Runtime signal is observable FTZ/DAZ behavior on subnormal inputs.
