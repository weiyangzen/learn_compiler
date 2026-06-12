# Research: sources/cmake/Modules/Compiler/IAR-CXX.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/IAR`, `Compiler/CMakeCommonCompilerMacros`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_IAR_CXX_FLAG`, `CMAKE_CXX_STANDARD_COMPILE_OPTION`, `CMAKE_CXX_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX20_STANDARD_COMPILE_OPTION`, `CMAKE_CXX20_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX17_STANDARD_COMPILE_OPTION`, `CMAKE_CXX17_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX14_STANDARD_COMPILE_OPTION`, `CMAKE_CXX14_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX11_STANDARD_COMPILE_OPTION`, `CMAKE_CXX11_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX03_STANDARD_COMPILE_OPTION`.
- Notable helper invocations include `__compiler_iar_ilink(CXX)`, `__compiler_check_default_language_standard(CXX 5.10 98 8.10 14 8.40 17 10.10 20)`, `__compiler_check_default_language_standard(CXX 2.10 98 4.10 14 4.20 17)`, `__compiler_check_default_language_standard(CXX 1.10 98 2.10 14 2.21 17)`, `__compiler_check_default_language_standard(CXX 1.10 98 1.10 14 1.21 17)`, `__compiler_iar_xlink(CXX)`, `__compiler_check_default_language_standard(CXX 7.10 98 8.10 17)`, `__compiler_check_default_language_standard(CXX 5.10 98)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `NOT CMAKE_CXX_COMPILER_VERSION`, `NOT CMAKE_IAR_CXX_FLAG`, `(NOT CMAKE_CXX_STANDARD_COMPUTED_DEFAULT EQUAL 98`, `NOT CMAKE_CXX_STANDARD_COMPUTED_DEFAULT EQUAL 98`, `CMAKE_CXX_STANDARD_COMPUTED_DEFAULT GREATER_EQUAL 20`.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/IAR`, `Compiler/CMakeCommonCompilerMacros`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
- This file also emits status or fatal diagnostics during configure, which provide immediate evidence that its detection/setup branches executed.
