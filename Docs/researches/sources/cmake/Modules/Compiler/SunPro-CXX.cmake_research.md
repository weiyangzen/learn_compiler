# Research: sources/cmake/Modules/Compiler/SunPro-CXX.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/SunPro`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_CXX_VERBOSE_FLAG`, `CMAKE_CXX_COMPILE_OPTIONS_PIC`, `CMAKE_CXX_COMPILE_OPTIONS_PIE`, `_CMAKE_CXX_PIE_MAY_BE_SUPPORTED_BY_LINKER`, `CMAKE_CXX_LINK_OPTIONS_PIE`, `CMAKE_CXX_LINK_OPTIONS_NO_PIE`, `CMAKE_SHARED_LIBRARY_CXX_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_CXX_FLAGS`, `CMAKE_SHARED_LIBRARY_RUNTIME_CXX_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_CXX_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_SONAME_CXX_FLAG`, `CMAKE_DEPFILE_FLAGS_CXX`.
- Notable helper invocations include `__compiler_sunpro(CXX)`, `__compiler_check_default_language_standard(CXX 1 98)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/SunPro`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Most risk comes from the correctness of `CMAKE_<LANG>_*` variables, because downstream generators trust these settings without additional validation.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
