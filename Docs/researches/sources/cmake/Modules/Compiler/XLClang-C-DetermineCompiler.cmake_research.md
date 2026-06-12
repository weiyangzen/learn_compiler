# Research: sources/cmake/Modules/Compiler/XLClang-C-DetermineCompiler.cmake

## Purpose
This compiler-identification fragment teaches CMake how to recognize IBM's clang-based XL C compiler and derive its version components from predefined macros.

## Important APIs/Data Structures
It defines `_compiler_id_pp_test` as a preprocessor predicate requiring both `__ibmxl__` and `__clang__`. It also defines `_compiler_id_version_compute`, a multiline code snippet that maps `__ibmxl_version__`, `__ibmxl_release__`, `__ibmxl_modification__`, and `__ibmxl_ptf_fix_level__` into CMake's compiler-version placeholders.

## Control Flow
There is no executable control flow beyond variable assignment. The surrounding compiler-detection framework includes this file, evaluates `_compiler_id_pp_test` in generated identification source, and injects `_compiler_id_version_compute` into that source when the predicate matches.

## Dependencies
The file depends on CMake's internal compiler-ID machinery to interpret `_compiler_id_pp_test` and `_compiler_id_version_compute`. It has no local includes and no external runtime dependencies.

## Integration Points
It is part of the C language compiler-detection path for XLClang. The version values it exposes are later consumed by `XLClang-C.cmake` to choose standard flags and feature support.

## Risks
Detection is entirely macro-based, so any toolchain wrapper that suppresses or alters those predefined macros can misidentify the compiler. Version parsing is also tightly coupled to IBM's macro naming scheme.

## Test/Build Signals
Successful detection should produce a compiler ID matching the XLClang family and populate major, minor, patch, and tweak fields from the IBM macros. Downstream version-gated standard settings in the C module are the visible build-time effect.
