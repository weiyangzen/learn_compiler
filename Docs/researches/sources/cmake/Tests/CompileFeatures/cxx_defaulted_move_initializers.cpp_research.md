# Research: sources/cmake/Tests/CompileFeatures/cxx_defaulted_move_initializers.cpp

## Purpose
checks support for defaulted move operations and member initialization

## Important APIs/Data Structures
- This probe is intentionally minimal and checks support for defaulted move operations and member initialization.

## Control Flow
- This file is compile-focused and keeps runtime logic minimal, letting the build outcome carry most of the signal.

## Dependencies
- Compiled in a directory that also contains related fixture files such as `.gitattributes`, `CMakeLists.txt`, `CUDA_STANDARD_11.cu`, `CUDA_STANDARD_14.cu`, `CUDA_STANDARD_17.cu`.

## Integration Points
- The top-level `CompileFeatures/CMakeLists.txt` discovers and compiles this probe when the active toolchain advertises the relevant language mode or feature token.

## Risks
- Because the probe is intentionally tiny, false positives or negatives can still happen when compiler support differs from the exact construct used here.

## Test/Build Signals
- The main signal is whether the translation unit compiles under the requested feature or standard mode.

