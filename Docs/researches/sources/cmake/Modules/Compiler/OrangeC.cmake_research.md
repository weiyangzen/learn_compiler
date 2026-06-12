# Research: sources/cmake/Modules/Compiler/OrangeC.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_${lang}_CREATE_PREPROCESSED_SOURCE`, `CMAKE_${lang}_CREATE_ASSEMBLY_SOURCE`, `CMAKE_${lang}_COMPILE_OBJECT`, `CMAKE_DEPFILE_FLAGS_${lang}`, `CMAKE_${lang}_DEPFILE_FORMAT`, `CMAKE_${lang}_DEPENDS_USE_COMPILER`, `CMAKE_${lang}_LINK_MODE`, `CMAKE_${lang}_CREATE_STATIC_LIBRARY`, `CMAKE_${lang}_LINK_EXECUTABLE`, `CMAKE_${lang}_CREATE_SHARED_LIBRARY`, `CMAKE_${lang}_CREATE_SHARED_MODULE`, `CMAKE_LIBRARY_PATH_FLAG`.
- Local helpers are defined as macro `__compiler_orangec`.
- Notable helper invocations include `include_guard()`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Any defined macros/functions act as reusable setup hooks that sibling language modules or higher-level compiler modules call later in configure.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Most risk comes from the correctness of `CMAKE_<LANG>_*` variables, because downstream generators trust these settings without additional validation.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
