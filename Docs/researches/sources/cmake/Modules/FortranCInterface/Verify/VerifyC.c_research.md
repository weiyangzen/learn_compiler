# Research: sources/cmake/Modules/FortranCInterface/Verify/VerifyC.c

## Purpose
This file provides the plain C portion of the mixed-language verification executable. Its job is intentionally simple: prove that ordinary C code can be compiled and linked into the same program that also calls Fortran code.

## Important APIs/data structures
- Single function: `void VerifyC(void)`.
- Uses `printf()` from `<stdio.h>` to emit a visible marker string.

## Control flow
`VerifyC()` just prints `VerifyC` and returns. The significance is not the output content but the fact that the verification program can call a C function before calling the Fortran-generated symbol.

## Dependencies
- Standard C library: `<stdio.h>` and `printf`.
- Called by [`sources/cmake/Modules/FortranCInterface/Verify/main.c`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/FortranCInterface/Verify/main.c:1).

## Integration points
The file is compiled into the `VerifyFortranC` executable declared by the verification `CMakeLists.txt`. It participates in both C/Fortran and C++/Fortran verification modes because the executable always includes this C source.

## Risks
- Functionally there is almost no risk in this file. The only meaningful risk is if standard I/O linkage behaves differently under an unusual mixed-language toolchain setup, which would then surface as a broader verification failure.

## Test/build signals
Successful compilation and linkage of `VerifyC.c` into the verification executable is the signal that matters. If the built program is ever run manually, the printed `VerifyC` line is a lightweight runtime marker.
