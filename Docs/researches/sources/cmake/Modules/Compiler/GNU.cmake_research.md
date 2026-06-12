# Research: sources/cmake/Modules/Compiler/GNU.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/CMakeCommonCompilerMacros`.

## Important APIs/Data Structures
- Important variables set here include `__COMPILER_GNU`, `__pch_header_C`, `__pch_header_CXX`, `__pch_header_OBJC`, `__pch_header_OBJCXX`, `CMAKE_${lang}_VERBOSE_FLAG`, `CMAKE_${lang}_COMPILE_OPTIONS_WARNING_AS_ERROR`, `CMAKE_${lang}_COMPILE_OPTIONS_PIC`, `CMAKE_${lang}_COMPILE_OPTIONS_PIE`, `CMAKE_${lang}_LINK_OPTIONS_PIE`, `CMAKE_${lang}_LINK_OPTIONS_NO_PIE`, `CMAKE_${lang}_COMPILE_OPTIONS_VISIBILITY`.
- Local helpers are defined as macro `__compiler_gnu`, macro `__compiler_gnu_c_standards`, macro `__compiler_gnu_cxx_standards`.
- Notable helper invocations include `get_property(_IN_TC GLOBAL PROPERTY IN_TRY_COMPILE)`, `separate_arguments(_COMPILER_ARGS NATIVE_COMMAND "${CMAKE_${lang}_COMPILER_ARG1}")`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `__COMPILER_GNU`, `NOT CMAKE_${lang}_COMPILER_VERSION VERSION_LESS 3.4`, `NOT CMAKE_${lang}_COMPILER_VERSION VERSION_LESS 4.0`, `CMAKE_${lang}_COMPILER_ID STREQUAL "GNU" AND _IN_TC AND NOT CMAKE_FORCE_DEPFILES`, `NOT "x${lang}" STREQUAL "xFortran"`.
- Any defined macros/functions act as reusable setup hooks that sibling language modules or higher-level compiler modules call later in configure.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/CMakeCommonCompilerMacros`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
