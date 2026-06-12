# Research: sources/cmake/Tests/CompileFeatures/cxx_extended_friend_declarations.cpp

## Purpose
checks support for extended friend declarations

## Important APIs/Data Structures
- This probe is intentionally minimal and checks support for extended friend declarations.
- `B()` is one of the concrete functions or methods implemented or declared here.
- `getBValue()` is one of the concrete functions or methods implemented or declared here.
- `someFunc()` is one of the concrete functions or methods implemented or declared here.

## Control Flow
- `B()` contains the file’s primary behavior and is called either by the test harness or by neighboring fixture code.
- `getBValue()` contains the file’s primary behavior and is called either by the test harness or by neighboring fixture code.
- `someFunc()` contains the file’s primary behavior and is called either by the test harness or by neighboring fixture code.

## Dependencies
- Compiled in a directory that also contains related fixture files such as `.gitattributes`, `CMakeLists.txt`, `CUDA_STANDARD_11.cu`, `CUDA_STANDARD_14.cu`, `CUDA_STANDARD_17.cu`.

## Integration Points
- The top-level `CompileFeatures/CMakeLists.txt` discovers and compiles this probe when the active toolchain advertises the relevant language mode or feature token.

## Risks
- Because the probe is intentionally tiny, false positives or negatives can still happen when compiler support differs from the exact construct used here.

## Test/Build Signals
- The main signal is whether the translation unit compiles under the requested feature or standard mode.

