# Research: sources/cmake/Modules/CMakeCXXCompilerABI.cpp

## Purpose
This C++ source is the ABI probe used to extract low-level facts about the selected C++ compiler and target, mirroring the C variant but enforcing C++ mode.

## Important APIs/Data Structures
- Includes `CMakeCompilerABI.h`.
- `main` references the encoded `INFO:` marker objects so they remain in the produced binary.
- Uses a preprocessor guard that errors if a C compiler is selected for C++.

## Control Flow
- Compile-time check verifies C++ mode.
- Runtime logic simply sums bytes/characters from marker data to keep those objects live.

## Dependencies
- Depends on `CMakeCompilerABI.h`.
- Compiled and parsed by `CMakeDetermineCompilerABI.cmake`.

## Integration Points
- Used by the C++ compiler ABI detection flow during language enablement.
- Parsed as a binary artifact, not for program output.

## Risks
- Same optimization-retention risk as the C variant, though the access pattern is designed to avoid elimination.
- Immediate compile failure is the expected safeguard for wrong front-end selection.

## Test/Build Signals
- Success is a compiled probe binary containing recognizable `INFO:` strings.
- Failures indicate a broken or misidentified C++ toolchain.
