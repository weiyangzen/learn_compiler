# Research: sources/cmake/Modules/FindLAPACK.cmake

## Purpose
`FindLAPACK.cmake` is a large, vendor-aware resolver for LAPACK implementations. It builds on top of `FindBLAS`, searches many packaging conventions, verifies candidates by link-testing known LAPACK symbols, and exposes a normalized `LAPACK::LAPACK` target.

## Important APIs/Data Structures
Public outputs include `LAPACK_FOUND`, `LAPACK_LIBRARIES`, `LAPACK_LINKER_FLAGS`, optional `LAPACK95_LIBRARIES`, and `LAPACK::LAPACK`. The main internal primitives are `_add_lapack_target()`, `CHECK_LAPACK_LIBRARIES()`, and `_lapack_find_dependency()`. Configuration behavior is driven by `BLA_VENDOR`, `BLA_STATIC`, `BLA_PREFER_PKGCONFIG`, `BLA_PKGCONFIG_LAPACK`, `BLA_SIZEOF_INTEGER`, `BLA_THREAD`, and `BLA_F95`.

## Control Flow
The module first loads either Fortran or C function-check helpers, then validates that at least one compiled language is enabled. It normalizes integer-size and threading preferences, resolves `BLAS` as a prerequisite, and optionally short-circuits through `pkg-config`. If that path does not succeed, it walks a long vendor cascade: Intel MKL, GotoBLAS, FlexiBLAS, OpenBLAS, ArmPL, libFLAME, AOCL, SCSL, ACML, Apple Accelerate/vecLib, EML, Fujitsu SSL2, IBM ESSL, NVPL, NVHPC, libblastrampoline, and a generic `lapack` fallback. `CHECK_LAPACK_LIBRARIES()` searches candidate library names, applies extra library directories and suffix rules, and then link-tests symbols like `cheev` or `cheev_f95`. After success, the module strips BLAS duplication from the final imported target, preserves remaining link flags as interface options, handles the empty-library placeholder used for implicitly linked HPC compiler wrappers, and publishes `LAPACK::LAPACK`.

## Dependencies
It depends on `FindBLAS`, `FindPackageHandleStandardArgs.cmake`, `Threads` in some vendor paths, `PkgConfig`, `nvpl`, and either `CheckFortranFunctionExists.cmake` or `CheckFunctionExists.cmake`. Environment variables such as `BLA_VENDOR` and `MKLROOT` materially affect control flow.

## Integration Points
This module is tightly integrated with BLAS discovery and reuses `BLAS::BLAS` when available. Downstream code should prefer `LAPACK::LAPACK`, which encapsulates the final library set and avoids redundant BLAS entries.

## Risks
The vendor matrix is broad and path-heuristic heavy, so it is vulnerable to drift as packaging changes. Link probes can produce false negatives when extra runtime setup is required, and false positives remain possible if headers or ABI expectations are mismatched. Some options are strict enough to trigger fatal errors, such as unsupported `BLA_SIZEOF_INTEGER`/`BLA_THREAD` values or unsupported Int64 requests against Apple frameworks.

## Test/Build Signals
The strongest signals are successful symbol link checks, especially `cheev`/`cheev_f95`, and dependency resolution through `FindBLAS`. When `pkg-config` succeeds it becomes the top-level build signal; otherwise, the per-vendor probe sequence and any populated `LAPACK_NOT_FOUND_MESSAGE` explain success or failure.
