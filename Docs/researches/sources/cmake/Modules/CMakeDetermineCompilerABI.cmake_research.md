# Research: sources/cmake/Modules/CMakeDetermineCompilerABI.cmake

## Purpose
This internal module compiles a language-specific ABI probe and mines the resulting binary and verbose build output for target ABI facts, architecture ids, implicit include directories, implicit linker details, and linker identity. It is one of the core configure-time introspection steps behind CMake's toolchain model.

## Important APIs/Data Structures
- Includes `Internal/CMakeDetermineLinkerId.cmake`, `CMakeParseImplicitIncludeInfo.cmake`, `CMakeParseImplicitLinkInfo.cmake`, `CMakeParseLibraryArchitecture.cmake`, and `CMakeTestCompilerCommon`.
- Exposes `CMAKE_DETERMINE_COMPILER_ABI(lang src)`.
- Uses generated probe binaries like `CMakeDetermineCompilerABI_<lang>.bin`.
- Parses embedded `INFO:` markers such as `sizeof_dptr`, `byte_order`, `abi`, and `arch`.
- Populates variables including `CMAKE_<lang>_SIZEOF_DATA_PTR`, `_BYTE_ORDER`, `_COMPILER_ABI`, `_COMPILER_ARCHITECTURE_ID`, and implicit include/link directory/library lists.

## Control Flow
- Guards repeated execution with `CMAKE_<lang>_ABI_COMPILED`.
- Builds a `try_compile` with sanitized flags: strips `-Werror`, `-pipe`, and diagnostic-color options, forces locale to `C`, and for CUDA/HIP sets runtime-library/architecture adjustments.
- On success, optionally validates Apple universal-binary architecture expectations with `file(READ_MACHO ...)`.
- It then scans the copied probe binary for `INFO:` strings, parses architecture fallbacks, parses implicit include directories from verbose output, and either reuses early implicit link info or parses it from the link trace.

## Dependencies
- Strongly depends on the helper parsers and internal linker-id support listed above.
- Consumes language-specific verbose-flag variables and probe source files such as `CMakeCCompilerABI.c`.

## Integration Points
- Invoked from language enablement after compiler id is known.
- Feeds downstream language-information modules and platform logic with ABI, include, and link defaults.

## Risks
- This path is highly sensitive to compiler and linker output formatting.
- Locale forcing is necessary because parsers depend on English diagnostic text; failure to sanitize locale would break parsing.
- The Apple universal-binary validation contains platform-specific hard failures when requested and produced architectures diverge.

## Test/Build Signals
- Emits `CHECK_START`/`CHECK_PASS` messages around ABI detection.
- Failures manifest as unsuccessful `try_compile`, missing copied probe binaries, architecture mismatches, or inability to parse required markers from the produced artifact.
