# Research: sources/cmake/Tests/Complex/Library/testConly.h

## Purpose
This file belongs to the legacy Complex library regression fixture that checks exported C symbols and preprocessed-source generation and provides declarations or small compile-time contracts that sibling sources consume.

## Important APIs/data structures
- Preprocessor macro `CMakeTest_EXPORT`.
- Preprocessor macro `CMakeTest_EXPORT`.
- Preprocessor macro `CMakeTest_EXPORT`.

## Control flow
- There is no runtime control flow here; the file contributes declarations, macros, or inline definitions at compile time.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ComplexOneConfig/Executable/complex.cxx`, `sources/cmake/Tests/ComplexOneConfig/Library/testConly.c`.
- Shares its directory with `test_preprocess.cmake`, which together define the fixture behavior.
- Its declarations are part of the compile-time contract between the local libraries/executables and generated test binaries.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
