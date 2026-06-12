# Research: sources/cmake/Modules/CMakeDetermineOBJCXXCompiler.cmake

## Purpose
This module selects and identifies the Objective-C++ compiler, infers toolchain prefix details, resolves related binutils, and writes the `CMakeOBJCXXCompiler.cmake` cache snapshot. It is the Objective-C++ counterpart to the C++ and Objective-C compiler-detection modules.

## Important APIs/data structures
Key variables include `CMAKE_OBJCXX_COMPILER`, `CMAKE_OBJCXX_COMPILER_ARG1`, `CMAKE_OBJCXX_COMPILER_LIST`, `CMAKE_OBJCXX_COMPILER_ID`, `CMAKE_OBJCXX_COMPILER_ID_TOOL_MATCH_REGEX`, `_CMAKE_TOOLCHAIN_PREFIX`, and compatibility booleans like `CMAKE_COMPILER_IS_GNUOBJCXX` and `CMAKE_COMPILER_IS_CLANGOBJCXX`. It also records the environment variable name `OBJCXX`.

## Control flow
The file loads generic and platform-specific detection helpers, handles Xcode with a fixed Xcode type, and otherwise chooses a compiler from `OBJCXX` or fallback `CXX`, then generator defaults, then a `c++`/`g++`/`clang++` candidate list. It runs `CMakeDetermineCompilerId.cmake` against `CMakeOBJCXXCompilerId.mm`, sets legacy compatibility variables, derives cross-prefix information from the compiler basename or target triple, invokes `CMakeFindBinUtils`, and persists the final state with `configure_file`.

## Dependencies
Dependencies include `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils`, optional `Compiler/<ID>-FindBinUtils`, and platform overrides under `Platform/`. It also relies on generator settings such as `CMAKE_GENERATOR_OBJCXX`, target-triple variables, and the platform info output directory.

## Integration points
The results feed into `CMakeOBJCXXInformation.cmake`, which creates default compile and link rules for Objective-C++ targets. The serialized compiler snapshot is also part of CMake's re-entry path for later configuration passes and feature checks.

## Risks
The compiler-name regexes are more complex than the Objective-C version because they try to classify `c++`, `g++`, `clang++`, and QNX-style names, so wrappers or renamed compilers can evade prefix inference. The ARMClang-specific test flag baked into compiler-id probing is also a narrow heuristic that can succeed or fail differently depending on the underlying driver contract.

## Test/build signals
Successful runs populate `CMAKE_OBJCXX_COMPILER`, `CMAKE_OBJCXX_COMPILER_ID`, and the generated `CMakeOBJCXXCompiler.cmake`. Failure modes include bad `OBJCXX` or `CXX` environment paths, empty compiler-id results, or later binutils mismatches caused by incorrect prefix deduction.
