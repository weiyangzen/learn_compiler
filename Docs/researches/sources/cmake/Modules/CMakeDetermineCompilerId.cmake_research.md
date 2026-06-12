# Research: sources/cmake/Modules/CMakeDetermineCompilerId.cmake

## Purpose
This module is CMake's central compiler-identification engine. It writes probe sources, builds them with language-specific flag combinations, parses the produced binaries and logs, and records compiler id, vendor, version, platform id, architecture id, and selected auxiliary facts such as MSVC include prefixes.

## Important APIs/data structures
The main entry point is `CMAKE_DETERMINE_COMPILER_ID(lang flagvar src)`. Supporting entry points are `CMAKE_DETERMINE_COMPILER_ID_WRITE`, `CMAKE_DETERMINE_COMPILER_ID_BUILD`, `CMAKE_DETERMINE_COMPILER_ID_MATCH_VENDOR`, `CMAKE_DETERMINE_COMPILER_ID_CHECK`, `CMAKE_DETERMINE_COMPILER_ID_VENDOR`, `CMAKE_DETERMINE_MSVC_SHOWINCLUDES_PREFIX`, and `CMAKE_DETERMINE_MSVC_I18N_DIR`. The file exchanges data through many `CMAKE_<lang>_*` variables, especially compiler id flags, produced output logs, detected vendor regex tables, and compiler/platform/version result variables.

## Control flow
The top-level function assembles test flags, normalizes compiler command state, and iterates through candidate flag sets until a compiler-id build succeeds or enough output is available to classify the compiler. It writes probe sources using templates from `CMakeCompilerIdDetection`, runs external build commands with `execute_process`, then parses the resulting artifacts and textual output to extract id markers, version digits, platform ids, architecture ids, and vendor matches. Specialized branches handle generators like Xcode, compiler wrappers, Visual Studio style diagnostics, Swift-specific behavior, and fallback vendor-only probing when full identification is not yet available.

## Dependencies
This module depends on `CMakeCompilerIdDetection` templates and on language-specific setup done before inclusion, especially variables like `CMAKE_<lang>_COMPILER`, vendor regex tables, source names, and tool-match regexes. It also relies on external compiler drivers, linkers, generated probe directories, and platform-specific helper files that define ABI and platform marker content.

## Integration points
Language detector modules such as Fortran, HIP, ISPC, Swift, Objective-C, and Objective-C++ include this file to populate their core `CMAKE_<lang>_COMPILER_ID` state. Downstream modules use these results to choose binutils, load `Compiler/<ID>-<lang>` rule files, determine implicit link information, and configure `CMake<Lang>Compiler.cmake` cache snapshots.

## Risks
The file is highly sensitive to compiler output format drift because its parsing logic depends on regexes, encoded markers, and toolchain-specific banner text. It also has a wide state surface: stale cache variables, partially successful probe builds, or mismatched tool-match regexes can produce misleading ids or versions without failing early.

## Test/build signals
Healthy runs populate `CMAKE_<lang>_COMPILER_ID`, `CMAKE_<lang>_COMPILER_VERSION`, platform and architecture ids, and a detailed `CONFIGURE_LOG` transcript of compile attempts. Failures usually appear as empty compiler-id variables, repeated unsuccessful flag probes, or fatal errors from architecture parsing branches that cannot classify the produced output.
