# Research: sources/cmake/Modules/Compiler/IAR.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_${lang}_COMPILE_OBJECT`, `CMAKE_${lang}_CREATE_PREPROCESSED_SOURCE`, `CMAKE_${lang}_CREATE_ASSEMBLY_SOURCE`, `CMAKE_DEPFILE_FLAGS_${lang}`, `CMAKE_${lang}_LINK_MODE`, `CMAKE_${lang}_COMPILE_OPTIONS_WARNING_AS_ERROR`, `CMAKE_${lang}_OUTPUT_EXTENSION_REPLACE`, `CMAKE_${lang}_RESPONSE_FILE_FLAG`, `CMAKE_${lang}_RESPONSE_FILE_LINK_FLAG`, `CMAKE_${lang}_ARCHIVE_FINISH`, `CMAKE_EXECUTABLE_SUFFIX`, `CMAKE_${lang}_OUTPUT_EXTENSION`.
- Local helpers are defined as macro `__compiler_iar_common`, macro `__compiler_iar_ilink`, macro `__compiler_iar_xlink`, macro `__assembler_iar_deps`.
- Notable helper invocations include `include_guard()`, `__compiler_iar_common(${lang})`.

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
