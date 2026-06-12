# Research: sources/cmake/Modules/Compiler/IntelLLVM-Fortran.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/IntelLLVM`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_Fortran_SUBMODULE_SEP`, `CMAKE_Fortran_SUBMODULE_EXT`, `CMAKE_Fortran_MODDIR_FLAG`, `CMAKE_Fortran_FORMAT_FIXED_FLAG`, `CMAKE_Fortran_FORMAT_FREE_FLAG`, `CMAKE_Fortran_COMPILE_WITH_DEFINES`, `CMAKE_Fortran_CREATE_PREPROCESSED_SOURCE`, `CMAKE_Fortran_CREATE_ASSEMBLY_SOURCE`, `CMAKE_Fortran_PREPROCESS_SOURCE`, `CMAKE_Fortran_COMPILE_OPTIONS_PREPROCESS_ON`, `CMAKE_Fortran_COMPILE_OPTIONS_PREPROCESS_OFF`.
- Notable helper invocations include `__compiler_intel_llvm(Fortran)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `CMAKE_HOST_WIN32`.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/IntelLLVM`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
