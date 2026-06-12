# Research: sources/cmake/Tests/CudaOnly/SeparateCompilation/file1.h

## Purpose
This file belongs to the CUDA-only separate compilation fixture and provides declarations or small compile-time contracts that sibling sources consume.

## Important APIs/data structures
- Preprocessor macro `EXPORT`.
- Preprocessor macro `IMPORT`.
- Preprocessor macro `EXPORT`.
- Preprocessor macro `IMPORT`.
- Type `result_type` is declared here.

## Control flow
- There is no runtime control flow here; the file contributes declarations, macros, or inline definitions at compile time.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ComplexOneConfig/Executable/complex.cxx`, `sources/cmake/Tests/Cuda/Complex/file2.h`, `sources/cmake/Tests/Cuda/Complex/main.cpp`, `sources/cmake/Tests/Cuda/ProperLinkFlags/main.cxx`, `sources/cmake/Tests/CudaOnly/ResolveDeviceSymbols/file2.h`.
- Shares its directory with `CMakeLists.txt`, `file2.h`, which together define the fixture behavior.
- Its declarations are part of the compile-time contract between the local libraries/executables and generated test binaries.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
