# Research: sources/cmake/Modules/Compiler/PGI.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/CMakeCommonCompilerMacros`.

## Important APIs/Data Structures
- Important variables set here include `__COMPILER_PGI`, `CMAKE_${lang}_VERBOSE_FLAG`, `CMAKE_${lang}_LINKER_WRAPPER_FLAG`, `CMAKE_${lang}_LINKER_WRAPPER_FLAG_SEP`, `CMAKE_${lang}_LINK_MODE`, `_CMAKE_${lang}_IPO_SUPPORTED_BY_CMAKE`, `_CMAKE_${lang}_IPO_MAY_BE_SUPPORTED_BY_COMPILER`, `CMAKE_${lang}_COMPILE_OPTIONS_IPO`, `CMAKE_${lang}_CREATE_PREPROCESSED_SOURCE`, `CMAKE_${lang}_CREATE_ASSEMBLY_SOURCE`.
- Local helpers are defined as macro `__compiler_pgi`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `__COMPILER_PGI`, `CMAKE_HOST_WIN32`, `NOT CMAKE_SYSTEM_PROCESSOR STREQUAL ppc64le AND (NOT CMAKE_HOST_WIN32 OR CMAKE_${lang}_COMPILER_VERSION VERSION_LESS 16.3) AND CMAKE_${lang}_COMPILER_VERSION VERSION_LESS 23.3`.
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
