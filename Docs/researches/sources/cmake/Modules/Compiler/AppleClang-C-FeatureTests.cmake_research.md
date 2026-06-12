# Research: sources/cmake/Modules/Compiler/AppleClang-C-FeatureTests.cmake

## Purpose
Defines compile-feature test expressions for a specific compiler/language combination by mapping language-standard or vendor builtins to `_cmake_feature_test_*` variables.

## Important APIs/Data Structures
Important data are the feature-expression variables written by the file, such as _cmake_oldestSupported, AppleClang_C11, _cmake_feature_test_c_static_assert, AppleClang_C99, _cmake_feature_test_c_restrict, _cmake_feature_test_c_variadic_macros, AppleClang_C90, _cmake_feature_test_c_function_prototypes. These are consumed by later compile-feature recording logic rather than invoked directly.

## Control Flow
The file is declarative: it establishes baseline support predicates, then assigns per-feature boolean expressions that the compiler-feature pipeline can evaluate while populating `CMAKE_<LANG>_COMPILE_FEATURES`.

## Dependencies
These files depend on compiler predefined macros such as `__clang_major__`, `__cplusplus`, or `__STDC_VERSION__`, and in some cases on a sibling feature list include like `Clang-CXX-TestableFeatures.cmake`.

## Integration Points
They plug into CMake’s compile-feature discovery path, influencing `target_compile_features()` resolution and language-standard negotiation.

## Risks
A wrong predicate silently misreports feature availability, which can either reject valid code paths or enable code that the compiler cannot actually handle.

## Test/Build Signals
There is no standalone runtime signal. Correct behavior is observed later when compile-feature sets and language-standard decisions match the real compiler.
