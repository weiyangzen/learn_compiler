# Research: sources/cmake/Modules/CheckFortranFunctionExists.cmake

## Purpose
Implements a Fortran-specific existence probe that checks whether a named external procedure can be linked and called from a tiny test program.

## Important APIs/Data Structures
Public API: `macro(CHECK_FORTRAN_FUNCTION_EXISTS FUNCTION VARIABLE)`. Important data include the generated `__CheckFunction_testFortranCompilerSource` program text and optional link customizations built from `CMAKE_REQUIRED_LINK_OPTIONS`, `CMAKE_REQUIRED_LIBRARIES`, and `CMAKE_REQUIRED_LINK_DIRECTORIES`.

## Control Flow
If the cache variable is not already defined, the macro logs the check start, builds a tiny Fortran program that declares the requested symbol as `external` and calls it, then runs `try_compile()` with any required link additions. On success it caches `1`; otherwise it caches an empty string and reports failure.

## Dependencies
The module requires an enabled Fortran compiler plus any external libraries needed to satisfy the symbol. It uses only `try_compile()` and does not depend on a separate companion source file.

## Integration Points
Projects use it during configure-time library probing, especially when they need to ask whether an external Fortran routine is link-visible.

## Risks
The documentation warning is visible in the implementation: this test cannot discover module-provided procedures because it only models an external call. Name-mangling and calling-convention differences can also make link-only Fortran probes fragile across toolchains.

## Test/Build Signals
The main signal is the `try_compile()` result stored in the cache variable. `CHECK_START`, `CHECK_PASS`, and `CHECK_FAIL` messages make the probe visible in configure logs.
