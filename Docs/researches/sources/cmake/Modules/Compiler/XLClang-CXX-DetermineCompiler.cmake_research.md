# Research: sources/cmake/Modules/Compiler/XLClang-CXX-DetermineCompiler.cmake

## Purpose
This file performs compiler-ID setup for the C++ frontend of IBM XLClang. It provides the preprocessor signature and version extraction code used by CMake's detection source.

## Important APIs/Data Structures
Like the C variant, it defines `_compiler_id_pp_test` as `defined(__ibmxl__) && defined(__clang__)` and fills `_compiler_id_version_compute` with macro-to-version mappings based on IBM's predefined version macros.

## Control Flow
The file is declarative only. CMake's compiler-identification generator includes it, checks the preprocessor predicate, and expands the provided version-computation snippet into the generated test source.

## Dependencies
It depends entirely on CMake's internal compiler-ID infrastructure and IBM XLClang's predefined macros. There are no local includes or script-mode behaviors.

## Integration Points
The resulting version fields drive later C++ standard-selection logic in `XLClang-CXX.cmake`. It also contributes to the compiler ID string CMake uses to select the proper compiler module.

## Risks
Any mismatch between actual compiler macro definitions and the expected IBM names breaks identification or version parsing. Because the file duplicates the C-side logic, divergence between the two detection fragments is a maintenance risk.

## Test/Build Signals
The signal is successful compiler identification during configuration. If detection succeeds, later generated C++ compile lines will reflect the version-gated behavior in the paired XLClang C++ module.
