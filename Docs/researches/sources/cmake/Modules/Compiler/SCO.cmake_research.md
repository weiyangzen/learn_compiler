# Research: sources/cmake/Modules/Compiler/SCO.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.

## Important APIs/Data Structures
- Important variables set here include `__COMPILER_SCO`, `CMAKE_${lang}_COMPILE_OPTIONS_PIC`, `CMAKE_${lang}_COMPILE_OPTIONS_PIE`, `CMAKE_${lang}_COMPILE_OPTIONS_DLL`, `CMAKE_SHARED_LIBRARY_${lang}_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_${lang}_FLAGS`, `CMAKE_${lang}_LINKER_WRAPPER_FLAG`, `CMAKE_${lang}_LINKER_WRAPPER_FLAG_SEP`, `CMAKE_${lang}_LINK_MODE`.
- Local helpers are defined as macro `__compiler_sco`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `__COMPILER_SCO`.
- Any defined macros/functions act as reusable setup hooks that sibling language modules or higher-level compiler modules call later in configure.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
