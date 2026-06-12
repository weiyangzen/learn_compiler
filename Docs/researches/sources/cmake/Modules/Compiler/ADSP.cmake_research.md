# Research: sources/cmake/Modules/Compiler/ADSP.cmake

## Purpose
Defines the core behavior for a compiler family by setting canonical `CMAKE_<LANG>_*` variables, tool wrappers, output conventions, and family-specific helper macros/functions.

## Important APIs/Data Structures
Important entry points are macro __compiler_adsp. Important variables assigned here include CMAKE_EXECUTABLE_SUFFIX, CMAKE_${lang}_OUTPUT_EXTENSION, CMAKE_${lang}_LINKER_WRAPPER_FLAG, CMAKE_${lang}_LINKER_WRAPPER_FLAG_SEP, CMAKE_${lang}_LINK_MODE, _CMAKE_${lang}_ADSP_FLAGS, CMAKE_DEPFILE_FLAGS_${lang}, CMAKE_${lang}_COMPILE_OBJECT. Commands present include basic set()/string() configuration.

## Control Flow
These files typically guard against duplicate loading, validate prerequisite tool paths, gather family-specific metadata with helper functions, and then publish canonical compile, link, archive, output, and wrapper variables that later language-specific files extend. In the ARMClang case, the module also queries the compiler and linker with `execute_process()` to derive supported CPU and architecture lists before deciding which flags to seed.

## Dependencies
Direct dependencies are implicit through the canonical variables this file expects and produces. Visible local includes: none. The wider CMake language-enablement pipeline consumes these published variables immediately after compiler identification.

## Integration Points
This module is the family-level substrate for sibling language files such as `*-C.cmake`, `*-CXX.cmake`, or `*-ASM.cmake`. Those language files generally include the family base first and then add per-language standards or depfile behavior.

## Risks
Because these variables define the command templates used to build real targets, a single wrong suffix, wrapper flag, or tool path propagates into every generated rule for that compiler family.

## Test/Build Signals
Signals are indirect but decisive: successful language enablement, correct generated compile/link command lines, and functioning downstream `try_compile()` or normal target builds.
