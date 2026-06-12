# Research: sources/cmake/Modules/CMakeTestSwiftCompiler.cmake

## Purpose
- Performs a minimal Swift compile check and persists the compiler metadata file, while also seeding Swift implicit include directories.

## Important APIs/Data Structures
- Uses `CMAKE_Swift_COMPILER_WORKS`, `Swift_TEST_WAS_RUN`, `__CMAKE_Swift_TEST_SOURCE`, `__CMAKE_Swift_COMPILER_OUTPUT`, and generated `CMakeSwiftCompiler.cmake`.
- Copies `_CMAKE_Swift_IMPLICIT_INCLUDE_DIRECTORIES_INIT` into `CMAKE_Swift_IMPLICIT_INCLUDE_DIRECTORIES` after success.

## Control Flow
- Forced mode exits immediately.
- Otherwise it clears stale cache state, compiles a tiny Swift struct definition via `try_compile`, and on failure emits a fatal error with the compiler output.
- On success it prints `works` if it actually ran the test, initializes implicit include directories from earlier discovery state, configures `CMakeSwiftCompiler.cmake`, includes it, and clears transient variables.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `try_compile`, and `CMakeSwiftCompiler.cmake.in`.

## Integration Points
- Used during `enable_language(Swift)` before later Swift rule setup and target generation.

## Risks
- Unlike C/C++, the module explicitly notes that ABI information is not yet detected here, so platform modeling is shallower.

## Test/Build Signals
- Positive signals are `CMAKE_Swift_COMPILER_WORKS`, initialized implicit include directories, and the generated compiler metadata file.
- Failure is an immediate fatal configure-time diagnostic.
