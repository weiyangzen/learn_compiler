# Research: sources/cmake/Modules/Compiler/XL-CXX.cmake

## Purpose
This module specializes CMake's generic XL compiler support for the C++ language. It layers C++-specific defaults on top of `Compiler/XL`, sets optimization/debug presets, enables thread-safe code generation, and maps CMake language-standard requests to XL command-line flags.

## Important APIs/Data Structures
`include(Compiler/XL)` imports the shared XL macro definitions. `__compiler_xl(CXX)` is the main setup entry point and populates core compiler variables such as PIC, response-file, linker-wrapper, and depfile support. The file then mutates language-specific cache initializers like `CMAKE_CXX_FLAGS_*_INIT`, standard-selection variables like `CMAKE_CXX11_STANDARD_COMPILE_OPTION`, and the compile rule template `CMAKE_CXX_COMPILE_OBJECT`.

## Control Flow
Configuration is linear. The module first imports common XL behavior, then appends release/minsize `-DNDEBUG` and baseline `-qthreaded`. A version gate for XL 10.1+ fills in C++98 and C++11 standard flag mappings and advertises C++11 support even though the comment notes it is approximate. A nested gate enables C++14 options only for XL 16.1.0+ on Linux. It then calls `__compiler_check_default_language_standard(CXX 10.1 98)` so CMake can infer the compiler's default standard, and finally overrides the object compile command to force XL's `-+` C++ mode.

## Dependencies
The module depends directly on `Compiler/XL.cmake` and indirectly on `Compiler/CMakeCommonCompilerMacros` through that include. It also relies on CMake's built-in `__compiler_check_default_language_standard` helper being available in the compiler-module environment.

## Integration Points
This file is loaded by CMake's compiler identification and language-enablement path when the active C++ compiler is IBM XL. The variables it sets are consumed later by generated build rules, feature checks, and `target_compile_features()` resolution.

## Risks
The deliberate claim of full C++11 support is a compatibility shortcut and may allow projects to request language features the compiler does not fully implement. The C++98 behavior differs between Linux and non-Linux platforms, so cross-platform behavior can diverge. The custom compile rule hard-codes `-+`, so downstream logic that expects the default driver mode must align with this override.

## Test/Build Signals
The file emits no tests, but it provides clear build-time signals through generated command lines. Successful use should show XL C++ builds with `-qthreaded`, version-appropriate `-qlanglvl` or `-std`-style flags, and object compilation using `<CMAKE_CXX_COMPILER> -+ ... -c <SOURCE>`.
