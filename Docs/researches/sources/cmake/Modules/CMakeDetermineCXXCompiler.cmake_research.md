# Research: sources/cmake/Modules/CMakeDetermineCXXCompiler.cmake

## Purpose
This module is the C++ counterpart to `CMakeDetermineCCompiler.cmake`: it finds the C++ compiler, runs compiler-id detection, derives toolchain metadata, locates binutils, and writes the persistent compiler cache file.

## Important APIs/Data Structures
- Includes `CMakeDetermineCompiler.cmake`.
- Uses platform hooks `Platform/<system>-Determine-CXX` and `Platform/<system>-CXX`.
- Inputs include `CXX`, `CMAKE_GENERATOR_CXX`, `CMAKE_CXX_COMPILER`, and `CMAKE_CXX_COMPILER_TARGET`.
- Defines `CMAKE_CXX_COMPILER_ID_TEST_FLAGS` and invokes `CMAKE_DETERMINE_COMPILER_ID(CXX CXXFLAGS CMakeCXXCompilerId.cpp)`.
- Persists to `${CMAKE_PLATFORM_INFO_DIR}/CMakeCXXCompiler.cmake`.

## Control Flow
- Handles Visual Studio, Green Hills, and Xcode specially.
- Otherwise resolves the compiler from environment, generator defaults, or a fallback list including `CC`, `c++`, `g++`, `icpx`, `icx`, and `clang++`.
- Runs compiler-id detection if needed, sets legacy GNU markers, infers front-end variant for Clang/IntelLLVM when loading cached ids, derives toolchain prefix/suffix heuristically, and finds binutils.

## Dependencies
- Depends on `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils.cmake`, and optional compiler-specific binutils helpers.
- Uses `CMakePlatformId.h.in`.

## Integration Points
- Core component of `enable_language(CXX)`.
- Shares `_CMAKE_TOOLCHAIN_PREFIX` logic with the C detection path and feeds downstream platform/language initialization.

## Risks
- Same candidate-order and regex fragility as the C detector.
- Cross-toolchain inference for Clang, QCC, TI, and GNU-like drivers is heuristic.
- Front-end variant defaults for cached ids must stay aligned with newer compiler-driver modes.

## Test/Build Signals
- Invalid `CXX` environment input causes fatal failure.
- Positive signals are successful compiler identification, persisted compiler cache content, and later successful C++ language enablement.
