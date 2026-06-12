# Research: sources/cmake/Modules/Compiler/OpenWatcom.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_LIBRARY_PATH_FLAG`, `CMAKE_LINK_LIBRARY_FLAG`, `CMAKE_LINK_LIBRARY_FILE_FLAG`, `CMAKE_LINK_OBJECT_FILE_FLAG`, `CMAKE_WCL_QUIET`, `CMAKE_WLINK_QUIET`, `CMAKE_LIB_QUIET`, `CMAKE_C_${type}_USE_WATCOM_QUOTE`, `CMAKE_CXX_${type}_USE_WATCOM_QUOTE`, `CMAKE_${lang}_LINK_MODE`, `CMAKE_C_CREATE_IMPORT_LIBRARY`, `CMAKE_CXX_CREATE_IMPORT_LIBRARY`.
- Notable helper invocations include `include_guard()`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `CMAKE_VERBOSE_MAKEFILE`, `NOT _CMAKE_WATCOM_VERSION`, `CMAKE_C_COMPILER_VERSION`, `"${_compiler_id}" STREQUAL "OpenWatcom"`, `"${_compiler_version}" VERSION_LESS 1.7`.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
