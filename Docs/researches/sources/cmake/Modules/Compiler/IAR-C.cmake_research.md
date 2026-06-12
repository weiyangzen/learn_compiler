# Research: sources/cmake/Modules/Compiler/IAR-C.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/IAR`, `Compiler/CMakeCommonCompilerMacros`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_C_EXTENSION_COMPILE_OPTION`, `CMAKE_C17_STANDARD_COMPILE_OPTION`, `CMAKE_C17_EXTENSION_COMPILE_OPTION`, `CMAKE_C11_STANDARD_COMPILE_OPTION`, `CMAKE_C11_EXTENSION_COMPILE_OPTION`, `CMAKE_C99_STANDARD_COMPILE_OPTION`, `CMAKE_C99_EXTENSION_COMPILE_OPTION`, `CMAKE_C90_STANDARD_COMPILE_OPTION`, `CMAKE_C90_EXTENSION_COMPILE_OPTION`, `CMAKE_C_OUTPUT_EXTENSION`.
- Notable helper invocations include `__compiler_iar_ilink(C)`, `__compiler_check_default_language_standard(C 5.10 90 6.10 99 8.10 11 8.40 17)`, `__compiler_check_default_language_standard(C 1.10 90 2.10 99 4.10 11 4.20 17)`, `__compiler_check_default_language_standard(C 1.10 90 1.10 99 2.10 11 2.21 17)`, `__compiler_check_default_language_standard(C 2.10 90 2.10 99 4.10 11 4.20 17)`, `__compiler_check_default_language_standard(C 1.10 90 1.10 99 1.10 11 1.21 17)`, `__compiler_iar_xlink(C)`, `__compiler_check_default_language_standard(C 7.10 99 8.10 17)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `NOT CMAKE_C_COMPILER_VERSION`, `(NOT CMAKE_C_STANDARD_COMPUTED_DEFAULT EQUAL 99`, `CMAKE_C_STANDARD_COMPUTED_DEFAULT GREATER_EQUAL 17`, `CMAKE_C_STANDARD_COMPUTED_DEFAULT GREATER_EQUAL 11`, `CMAKE_C_STANDARD_COMPUTED_DEFAULT EQUAL 99`.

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
