# Research: sources/cmake/Modules/FortranCInterface/Verify/CMakeLists.txt

## Purpose
This is the verification subproject used by `FortranCInterface_VERIFY()`. Unlike the main detector, it is not trying to infer mangling; it is trying to prove that the current C/Fortran or C++/Fortran compiler pair can compile and link a minimal mixed-language program.

## Important APIs/data structures
- Option: `VERIFY_CXX` toggles whether the verification is C/Fortran or C++/Fortran.
- `include(FortranCInterface)`: reuses the already detected mangling information.
- `FortranCInterface_HEADER(VerifyFortran.h SYMBOLS VerifyFortran)`: generates the bridge header for the verification routine.
- Targets: `VerifyFortran` static library and `VerifyFortranC` executable.
- Conditional source: `VerifyCXX.cxx` and `-DVERIFY_CXX`.

## Control flow
The project enables C and Fortran, optionally enables CXX, applies an LFortran separate-compilation workaround, includes the main `FortranCInterface` module, and generates `VerifyFortran.h`. It then builds a Fortran static library and a C/C++ executable that calls both native and Fortran routines. If verification is C-only, it forces `LINKER_LANGUAGE C` so the C linker path is exercised explicitly.

## Dependencies
- Internal sources in the same directory: `VerifyFortran.f`, `main.c`, `VerifyC.c`, optionally `VerifyCXX.cxx`.
- Main module: [`sources/cmake/Modules/FortranCInterface.cmake`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/FortranCInterface.cmake:1).
- Toolchain behavior: LFortran version-dependent options.

## Integration points
`FortranCInterface_VERIFY()` drives this subproject through `try_compile()` and captures its build output into `VerifyC/output.txt` or `VerifyCXX/output.txt`. The project is therefore an internal validation artifact, not a public build target.

## Risks
- The project verifies only a minimal call path, so it cannot catch every runtime-library or ABI interaction issue.
- The explicit `LINKER_LANGUAGE C` path is useful but also means the verification is sensitive to toolchain-specific linker front-end behavior.
- It inherits all mangling assumptions from the main detection step, so a false positive there can cascade here.

## Test/build signals
The primary signal is whether target `VerifyFortranC` can be built by `try_compile()`. When `VERIFY_CXX` is enabled, successful C++ language enablement and compilation of `VerifyCXX.cxx` are additional indicators. The outer module persists the full compiler output to `output.txt` for diagnostics.
