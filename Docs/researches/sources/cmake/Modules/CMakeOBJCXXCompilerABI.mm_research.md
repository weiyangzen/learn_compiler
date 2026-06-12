# Research: sources/cmake/Modules/CMakeOBJCXXCompilerABI.mm

## Purpose
This Objective-C++ source file is the ABI probe program used by CMake to extract pointer-size, byte-order, ABI id, and architecture id information during Objective-C++ compiler testing. It is not a build rule module; it is a tiny executable payload for configuration-time introspection.

## Important APIs/data structures
The file includes `CMakeCompilerABI.h`, which provides arrays such as `info_sizeof_dptr`, `info_byte_order_big_endian`, `info_byte_order_little_endian`, and conditionally `info_abi` and `info_arch`. The `main` function sums elements indexed by `argc` so the linker keeps those symbols in the produced binary for later parsing.

## Control flow
Compilation first verifies that the translation unit is being compiled as C++, aborting with `#error` if a C compiler was selected for Objective-C++. At runtime the `main` function accumulates values from the ABI metadata arrays and returns the sum, but the real purpose is the presence of those arrays in the binary, not the numeric return value itself.

## Dependencies
The file depends on `CMakeCompilerABI.h` generated or provided by CMake's compiler-ABI detection framework, plus optional preprocessor defines `ABI_ID` and `ARCHITECTURE_ID`. It also requires an Objective-C++ compiler mode capable of compiling `.mm` sources as C++.

## Integration points
Compiler-detection and ABI-probing logic compile this file to determine Objective-C++ data-model and architecture properties, which later feed into rule modules and platform files. Its binary is parsed by CMake internals rather than executed for user-facing behavior.

## Risks
The source intentionally assumes the compiler front-end and language mode are correct; if the wrong compiler is selected, the compile-time `#error` trips immediately. Its metadata model also depends on `CMakeCompilerABI.h` keeping the expected symbol names and array layout.

## Test/build signals
Success is a compiled probe binary containing the expected ABI marker symbols, which lets CMake infer pointer size, endianness, ABI, and architecture. Failure is immediate if a non-C++ compiler handles the file or if the required ABI header machinery is missing.
