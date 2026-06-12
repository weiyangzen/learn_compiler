# Research: sources/cmake/Modules/CMakeDetermineCCompiler.cmake

## Purpose
This module discovers, identifies, and persists the C compiler toolchain. It chooses compiler candidates from environment, generator, platform, and default lists; runs the compiler-id probe; derives toolchain prefix/suffix/sysroot metadata; finds associated binutils; and writes the cached compiler-info file for reloads.

## Important APIs/Data Structures
- Includes `CMakeDetermineCompiler.cmake`.
- Uses platform hooks `Platform/<system>-Determine-C` and `Platform/<system>-C`.
- Inputs include `CC`, `CMAKE_GENERATOR_CC`, `CMAKE_C_COMPILER`, and `CMAKE_C_COMPILER_TARGET`.
- Defines `CMAKE_C_COMPILER_ID_TEST_FLAGS` and optional `..._FIRST`.
- Invokes `CMAKE_DETERMINE_COMPILER_ID(C CFLAGS CMakeCCompilerId.c)`.
- Persists results to `${CMAKE_PLATFORM_INFO_DIR}/CMakeCCompiler.cmake`.

## Control Flow
- Generator-specific branches short-circuit Visual Studio, Green Hills, and Xcode handling.
- Otherwise it resolves explicit or environment-provided compilers, falling back to a default list like `cc`, `gcc`, `cl`, `icx`, or `clang`.
- If compiler id has not been run yet, it reads `CMakePlatformId.h.in`, appends extra vendor patterns, invokes compiler-id detection, and probes sysroot.
- It then heuristically derives toolchain prefix/suffix from the detected compiler name and includes binutils helpers.

## Dependencies
- Depends on `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils.cmake`, and optional `Compiler/<id>-FindBinUtils`.
- Uses `CMakePlatformId.h.in`.

## Integration Points
- Core part of `enable_language(C)` and any project/toolchain bootstrap involving C.
- Provides `_CMAKE_TOOLCHAIN_PREFIX` that other language detectors may reuse.

## Risks
- Compiler candidate order and name-regex heuristics are critical and platform-sensitive.
- Environment `CC` may include extra arguments; this module preserves them in `CMAKE_C_COMPILER_ARG1`, which downstream code must handle correctly.
- Misidentification of Clang/Intel front-end variants can leak into later flag-model decisions.

## Test/Build Signals
- Hard failures for invalid environment-provided compiler paths.
- Status and persisted cache output are the main signals; successful language enablement confirms the detection path worked.
