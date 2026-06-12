# Research: sources/cmake/Modules/CMakeDetermineOBJCCompiler.cmake

## Purpose
This module chooses the Objective-C compiler, identifies it, infers any cross-toolchain prefix, resolves binutils, and persists the resulting state in `CMakeOBJCCompiler.cmake`. It is the enablement path for the OBJC language.

## Important APIs/data structures
Important state includes `CMAKE_OBJC_COMPILER`, `CMAKE_OBJC_COMPILER_ARG1`, `CMAKE_OBJC_COMPILER_LIST`, `CMAKE_OBJC_COMPILER_ID`, `CMAKE_OBJC_COMPILER_ID_TOOL_MATCH_REGEX`, `_CMAKE_TOOLCHAIN_PREFIX`, `_CMAKE_COMPILER_SUFFIX`, and compatibility flags like `CMAKE_COMPILER_IS_GNUOBJC` and `CMAKE_COMPILER_IS_CLANGOBJC`. The environment variable name is finalized as `OBJC`.

## Control flow
After loading generic and platform-specific helpers, the file handles the Xcode case by setting the Xcode source type directly. For non-Xcode generators it prefers `OBJC` or fallback `CC` from the environment, then generator defaults, then a candidate list of `cc`, `gcc`, and `clang` variants. Once a compiler is selected it runs `CMakeDetermineCompilerId.cmake` on `CMakeOBJCCompilerId.m`, sets old compatibility booleans, infers a cross-toolchain prefix from the compiler basename or `CMAKE_OBJC_COMPILER_TARGET`, resolves binutils with `CMakeFindBinUtils`, and writes the configured compiler snapshot.

## Dependencies
The module depends on `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils`, optional `Compiler/<ID>-FindBinUtils`, and optional `Platform/<system>-Determine-OBJC` or `Platform/<system>-OBJC` files. It also consumes generator variables such as `CMAKE_GENERATOR_OBJC` and `CMAKE_PLATFORM_INFO_DIR`.

## Integration points
Its outputs are loaded later by `CMakeOBJCInformation.cmake`, which defines compile/link rule variables and incorporates platform and compiler-specific behavior. The configured snapshot is also used for reconfigure and `try_compile` workflows that need stable OBJC compiler metadata.

## Risks
Cross-prefix inference depends on regexes over compiler executable names and can be confused by wrappers or noncanonical names. The file also relies on Xcode link-line regex extraction and compiler-id probe output formats, so generator or compiler output drift can leave Objective-C partially identified even when a compiler path exists.

## Test/build signals
Success leaves `CMAKE_OBJC_COMPILER`, `CMAKE_OBJC_COMPILER_ID`, and a generated `CMakeOBJCCompiler.cmake` file. Typical failures are fatal errors for bad `OBJC` or `CC` environment paths, missing compiler-id results, or incorrect toolchain-prefix propagation causing later archiver/linker lookup issues.
