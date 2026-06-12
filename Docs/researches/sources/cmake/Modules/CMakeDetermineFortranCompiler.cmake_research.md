# Research: sources/cmake/Modules/CMakeDetermineFortranCompiler.cmake

## Purpose
This module selects the Fortran compiler, identifies its vendor and version, derives toolchain prefix and sysroot details, and writes the cached `CMakeFortranCompiler.cmake` snapshot used by later configure passes. It is the front door for enabling the Fortran language in a build tree.

## Important APIs/data structures
The file has no public function; it is executed for side effects. Key variables include `CMAKE_Fortran_COMPILER`, `CMAKE_Fortran_COMPILER_ARG1`, `CMAKE_Fortran_COMPILER_LIST`, `CMAKE_Fortran_COMPILER_ID`, vendor regex tables, implicit link information variables, `_CMAKE_TOOLCHAIN_PREFIX`, and the final `CMAKE_Fortran_COMPILER_ENV_VAR` set to `FC`.

## Control flow
It first loads generic and platform-specific compiler discovery helpers, then chooses a compiler from `FC`, generator defaults, or a preferred vendor-ordered candidate list. After locating the executable it builds compiler-id probes through `CMakeDetermineCompilerId.cmake`, falls back to preprocessing `CMakeTestGNU.c` for legacy GNU and MinGW/Cygwin detection, and for LLVMFlang targeting MSVC it runs a dedicated `-###` parse path to extract implicit link information early. It then derives toolchain prefix heuristics from the compiler basename, loads binutils discovery, serializes important state into `CMakeFortranCompiler.cmake`, and exposes `FC` as the environment variable name.

## Dependencies
The file depends on `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeParseImplicitLinkInfo.cmake`, `CMakeFindBinUtils`, and optional `Compiler/<ID>-FindBinUtils` logic. It also consumes platform modules under `Platform/`, external compiler drivers, and generator-provided variables such as `CMAKE_GENERATOR_FC` and `CMAKE_PLATFORM_INFO_DIR`.

## Integration points
Its outputs feed directly into `CMakeFortranInformation.cmake`, generator rule creation, ABI detection, implicit link parsing, and `try_compile` re-entry via the configured compiler snapshot file. Downstream toolchain logic also relies on its `_CMAKE_TOOLCHAIN_PREFIX` and sysroot variables to locate `ar`, `ranlib`, and related utilities consistently.

## Risks
The module encodes many vendor-specific heuristics, so new compiler names or changed banners can fall through to weaker legacy detection. The basename-derived toolchain-prefix logic is also brittle around wrappers and unusual executable names, which can cascade into wrong binutils selection even if the compiler itself was found correctly.

## Test/build signals
Successful configuration leaves a populated `CMAKE_Fortran_COMPILER`, non-empty compiler id and version variables, and a generated `CMakeFortranCompiler.cmake` under the platform info directory. Failures surface as fatal `FC` path errors, missing compiler id, or configure-log traces showing unsuccessful compiler-id and GNU fallback probes.
