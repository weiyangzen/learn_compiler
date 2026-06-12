# Research: sources/cmake/Modules/Compiler/MSVC-CXX-FeatureTests.cmake

## Purpose
- Declares feature-test expressions that map compiler/version macros to CMake language feature capabilities.
- Provides the per-feature boolean snippets that `CMakeCompileFeatures.cmake`-style logic evaluates when deciding which compile features a compiler can satisfy.

## Important APIs/Data Structures
- Core data variables are `_cmake_oldestSupported`, `_cmake_feature_test_cxx_decltype_incomplete_return_types`, `_cmake_feature_test_cxx_relaxed_constexpr`, `_cmake_feature_test_cxx_aggregate_default_initializers`, `_cmake_feature_test_cxx_variable_templates`, `MSVC_2015`, `_cmake_feature_test_cxx_alignas`, `_cmake_feature_test_cxx_alignof`, `_cmake_feature_test_cxx_attributes`, `_cmake_feature_test_cxx_attribute_deprecated`, `_cmake_feature_test_cxx_binary_literals`, `_cmake_feature_test_cxx_constexpr`.

## Control Flow
- Evaluation is data-driven: configure includes the file, reads the feature expressions, and later substitutes them into compiler feature probes or metadata decisions.

## Dependencies
- Depends on the surrounding compile-features pipeline to consume `_cmake_feature_test_*` variables and the oldest-supported guard aliases defined here.

## Integration Points
- These expressions influence `target_compile_features`, standard selection defaults, and compatibility diagnostics for projects using the compiler family.
- They must stay synchronized with the matching `Compiler/<Vendor>-<LANG>.cmake` flag tables so claimed features match emitted standard flags.

## Risks
- Incorrect feature predicates can silently overstate or understate compiler support, leading either to broken builds or unnecessarily rejected targets.
- Comments in these files often document vendor-specific macro quirks; losing those distinctions can mis-handle transitional releases.

## Test/Build Signals
- There are no commands to execute here; validation comes from compile-feature tests and projects that request specific language features during configure.
- A mismatch usually surfaces as wrong feature availability in generated buildsystem metadata rather than a direct error in this file.
