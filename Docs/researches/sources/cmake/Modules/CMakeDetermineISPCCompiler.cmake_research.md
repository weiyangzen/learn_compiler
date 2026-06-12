# Research: sources/cmake/Modules/CMakeDetermineISPCCompiler.cmake

## Purpose
This module locates the ISPC compiler, runs compiler-id detection, resolves companion binutils, and writes the cached `CMakeISPCCompiler.cmake` state for future configure steps. It is the enablement path for the ISPC language in Makefile and Ninja generators.

## Important APIs/data structures
The file works through side effects on `CMAKE_ISPC_COMPILER`, `CMAKE_ISPC_COMPILER_ARG1`, `CMAKE_ISPC_COMPILER_LIST`, `CMAKE_ISPC_COMPILER_ID`, `CMAKE_ISPC_PLATFORM_ID`, `_CMAKE_TOOLCHAIN_LOCATION`, and the vendor-match serialization helper `_SET_CMAKE_ISPC_COMPILER_ID_VENDOR_MATCH`. It also fixes `CMAKE_ISPC_COMPILER_ENV_VAR` to `ISPC`.

## Control flow
It first rejects unsupported generators, loads optional platform preferences, and then picks a compiler from the `ISPC` environment variable, a generator default, or a small candidate list that includes a toolchain prefix form. Once found, it sets a minimal compiler-id flag (`-o cmake_ispc_output`) to force file generation, invokes `CMakeDetermineCompilerId.cmake`, derives sysroot and toolchain location information, resolves binutils through `CMakeFindBinUtils`, and serializes the resulting state into `CMakeISPCCompiler.cmake`.

## Dependencies
The module depends on `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils`, and optional `Compiler/<ID>-FindBinUtils` hooks. It also relies on optional `Platform/<system>-Determine-ISPC` and `Platform/<system>-ISPC` modules plus the external `ispc` compiler binary.

## Integration points
Its outputs are consumed by `CMakeISPCInformation.cmake` to build rule variables, archive commands, and compile flags. The configured compiler snapshot also enables `try_compile` and reconfigure flows to reuse the chosen compiler without repeating discovery.

## Risks
ISPC support here is intentionally narrow and only supports Make and Ninja style generators, so projects using other generators fail immediately. The module also performs little vendor-specific recovery; if the compiler does not produce the expected probe output shape, later information modules will see an unset or incomplete compiler id.

## Test/build signals
Successful runs leave `CMAKE_ISPC_COMPILER`, `CMAKE_ISPC_COMPILER_ID`, and a generated `CMakeISPCCompiler.cmake` in the platform info directory. Failures typically appear as generator fatal errors, missing `ISPC` environment paths, or empty compiler-id variables after the identification pass.
