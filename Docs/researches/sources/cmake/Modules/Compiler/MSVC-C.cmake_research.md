# Research: sources/cmake/Modules/Compiler/MSVC-C.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/MSVC`, `Compiler/CMakeCommonCompilerMacros`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_C90_STANDARD_COMPILE_OPTION`, `CMAKE_C90_EXTENSION_COMPILE_OPTION`, `CMAKE_C99_STANDARD_COMPILE_OPTION`, `CMAKE_C99_EXTENSION_COMPILE_OPTION`, `CMAKE_C11_STANDARD_COMPILE_OPTION`, `CMAKE_C11_EXTENSION_COMPILE_OPTION`, `CMAKE_C_STANDARD_LATEST`, `CMAKE_C90_STANDARD__HAS_FULL_SUPPORT`, `CMAKE_C99_STANDARD__HAS_FULL_SUPPORT`, `CMAKE_C11_STANDARD__HAS_FULL_SUPPORT`, `CMAKE_C17_STANDARD_COMPILE_OPTION`, `CMAKE_C17_EXTENSION_COMPILE_OPTION`.
- Local helpers are defined as macro `cmake_record_c_compile_features`.
- Notable helper invocations include `__compiler_msvc(C)`, `_has_compiler_features_c(90)`, `_has_compiler_features_c(99)`, `__compiler_check_default_language_standard(C 19.27 99)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 19.27`, `CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 19.28`, `CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 19.39`.
- Any defined macros/functions act as reusable setup hooks that sibling language modules or higher-level compiler modules call later in configure.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/MSVC`, `Compiler/CMakeCommonCompilerMacros`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
