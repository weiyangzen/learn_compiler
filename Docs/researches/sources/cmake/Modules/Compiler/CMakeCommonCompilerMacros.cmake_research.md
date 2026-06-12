# Research: sources/cmake/Modules/Compiler/CMakeCommonCompilerMacros.cmake

## Purpose
Provides shared macros and helper functions used by multiple compiler modules to determine default language standards, record compile features, and discover `import std` metadata support.

## Important APIs/Data Structures
Important entry points are macro __compiler_check_default_language_standard, macro cmake_record_c_compile_features, macro cmake_record_cxx_compile_features, macro cmake_record_cuda_compile_features, macro cmake_record_hip_compile_features, function cmake_cxx_find_modules_json. Key data include standard-threshold pairs in `__compiler_check_default_language_standard`, per-language `cmake_record_*_compile_features` macros, and `cmake_cxx_find_modules_json()` for standard-library module metadata discovery.

## Control Flow
The module first enforces its include guard. `__compiler_check_default_language_standard` validates or guesses default language-standard settings depending on whether the compiler ID was forced. The `cmake_record_*_compile_features` macros walk descending standard levels and either record or verify features. `cmake_cxx_find_modules_json()` then checks generator support, experimental feature enablement, and compiler-specific helper availability before delegating to a compiler-family-specific import-std discovery function.

## Dependencies
It depends on many canonical compiler variables such as `CMAKE_<LANG>_COMPILER_VERSION`, `CMAKE_<LANG>_STANDARD_COMPUTED_DEFAULT`, the `_has_compiler_features_*` helpers supplied elsewhere in CMake, and optional compiler-specific `*-CXX-CXXImportStd.cmake` modules.

## Integration Points
This is foundational glue for the compiler module family. Language-specific compiler files include it to populate default standards and compile features, and C++ module support flows route through `cmake_cxx_find_modules_json()`.

## Risks
The file sits on a very broad critical path: wrong defaults, incorrect feature ordering, or premature `import std` checks affect almost every later target configuration decision.

## Test/Build Signals
Signals are indirect but high impact: correct values in `CMAKE_<LANG>_STANDARD_DEFAULT`, populated compile-feature lists, and a usable `CMAKE_CXX_STDLIB_MODULES_JSON` path when import-std discovery succeeds.
