# Research: sources/cmake/Modules/CMakeForceCompiler.cmake

## Purpose
This deprecated compatibility module lets toolchain files force compiler path and compiler-id variables without running CMake's normal compiler detection. It survives to support old cross-compilation setups, though modern CMake recommends direct compiler variables plus `CMAKE_TRY_COMPILE_TARGET_TYPE` instead.

## Important APIs/data structures
The public macros are `CMAKE_FORCE_C_COMPILER`, `CMAKE_FORCE_CXX_COMPILER`, and `CMAKE_FORCE_Fortran_COMPILER`. They manipulate `CMAKE_<lang>_COMPILER`, `CMAKE_<lang>_COMPILER_ID_RUN`, `CMAKE_<lang>_COMPILER_ID`, `CMAKE_<lang>_COMPILER_FORCED`, and old compatibility booleans such as `CMAKE_COMPILER_IS_GNUCC`, `CMAKE_COMPILER_IS_GNUCXX`, and `CMAKE_COMPILER_IS_GNUG77`.

## Control flow
Each macro emits a deprecation warning, stores the requested compiler path and id directly, marks compiler-id detection as already run, and sets a forced flag so later logic skips basic compiler tests. If the forced id matches GNU, the macro also sets the corresponding historical compatibility variable expected by older code.

## Dependencies
The module depends only on the toolchain file or caller supplying a plausible compiler executable and compiler-id string. It intentionally bypasses deeper dependencies like compiler-id probes, implicit link parsing, or toolchain feature discovery.

## Integration points
Legacy toolchain files include this module when they want to suppress normal compiler probing and seed just enough state for platform files to continue. Modern CMake code should avoid this path because later modules increasingly rely on metadata that these macros do not provide.

## Risks
Forcing compiler ids skips the increasingly rich detection pipeline that populates sysroot, implicit link, architecture, and feature information, so later modules can observe incomplete or inconsistent state. That gap is the core reason the module is deprecated.

## Test/build signals
The strongest signal is the deprecation warning emitted by each macro call. Apparent configure success can still mask deeper issues that emerge later when build rules or feature checks need metadata that was never detected.
