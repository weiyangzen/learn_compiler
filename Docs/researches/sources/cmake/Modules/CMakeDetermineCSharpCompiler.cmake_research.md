# Research: sources/cmake/Modules/CMakeDetermineCSharpCompiler.cmake

## Purpose
This module enables C# compiler detection for Visual Studio generators. It enforces generator support, runs the generic compiler-id mechanism for C#, extracts a version number from compiler help output, and writes the cached compiler-info file.

## Important APIs/Data Structures
- Rejects non-Visual-Studio generators.
- Includes `CMakeDetermineCompiler.cmake` and `CMakeDetermineCompilerId.cmake`.
- Seeds `CMAKE_CSharp_COMPILER_NAMES` with `csc`.
- Invokes `CMAKE_DETERMINE_COMPILER_ID(CSharp CSFLAGS CMakeCSharpCompilerId.cs)`.
- Parses `/help /preferreduilang:en-US` output to set `CMAKE_CSharp_COMPILER_VERSION`.

## Control Flow
- Immediate fatal error for unsupported generators.
- Runs compiler id only once per configure context.
- After identification, scans normalized help output line by line for a version regex and reports the result.
- Persists all discovered variables with `configure_file`.

## Dependencies
- Depends on `CMakeDetermineCompiler.cmake` and `CMakeDetermineCompilerId.cmake`.

## Integration Points
- Pairs with `CMakeCSharpInformation.cmake`.
- The generated cache file supports reloads in `try_compile` and later configure passes.

## Risks
- Generator support is intentionally narrow.
- Version extraction depends on stable English help text and explicitly forces preferred UI language to English to reduce parsing variance.

## Test/Build Signals
- Fatal error is the unsupported-generator signal.
- Successful compiler id plus a reported C# compiler version is the positive signal.
