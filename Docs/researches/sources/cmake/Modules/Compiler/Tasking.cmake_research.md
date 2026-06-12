# Research: sources/cmake/Modules/Compiler/Tasking.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/CMakeCommonCompilerMacros`.

## Important APIs/Data Structures
- Important variables set here include `_Tasking_CMAKE_LOADED`, `CMAKE_EXECUTABLE_SUFFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`, `CMAKE_TRY_COMPILE_TARGET_TYPE`, `BUILD_SHARED_LIBS`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `CMAKE_LINK_SEARCH_START_STATIC`, `CMAKE_TASKING_TOOLSET`, `CMAKE_${lang}_OUTPUT_EXTENSION`, `CMAKE_${lang}_VERBOSE_FLAG`, `CMAKE_${lang}_COMPILE_OPTIONS_PIC`, `CMAKE_${lang}_LINKER_WRAPPER_FLAG`.
- Local helpers are defined as macro `__compiler_tasking`.
- Notable helper invocations include `separate_arguments(_COMPILER_ARGS NATIVE_COMMAND "${CMAKE_${lang}_COMPILER_ARG1}")`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `_Tasking_CMAKE_LOADED`, `NOT CMAKE_TASKING_TOOLSET`, `"${lang}" STREQUAL "CXX"`, `CMAKE_${lang}_COMPILER_ARG1`.
- Any defined macros/functions act as reusable setup hooks that sibling language modules or higher-level compiler modules call later in configure.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/CMakeCommonCompilerMacros`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.
- This module also mutates global configuration state, so its decisions can affect shared-library support or default cache values beyond a single target.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
