# Research: sources/cmake/Modules/Internal/FeatureTesting.cmake

## Purpose
Discovers supported language standard features by generating feature test programs and parsing copied probe output.

## Important APIs/Data Structures
Defined entry points: macro `_record_compiler_features`, macro `_record_compiler_features_c`, macro `_record_compiler_features_cxx`, macro `_record_compiler_features_cuda`, macro `_record_compiler_features_hip`, macro `_has_compiler_features`, macro `_has_compiler_features_c`, macro `_has_compiler_features_cxx`. Included modules: `"${CMAKE_ROOT}/Modules/Compiler/${CMAKE_${lang}_COMPILER_ID}-${lang}-FeatureTests.cmake" OPTIONAL`. Notable invoked helpers: `_record_compiler_features`, `_has_compiler_features`. Key variables/properties: `CMAKE_C${std}_COMPILE_FEATURES`, `CMAKE_CXX${std}_COMPILE_FEATURES`, `CMAKE_CUDA${std}_COMPILE_FEATURES`, `CMAKE_HIP${std}_COMPILE_FEATURES`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. The critical path performs a `try_compile` probe and then post-processes the result/output into cached test state.

## Dependencies
Direct module dependencies: `"${CMAKE_ROOT}/Modules/Compiler/${CMAKE_${lang}_COMPILER_ID}-${lang}-FeatureTests.cmake" OPTIONAL`. External/runtime dependencies: `enabled CMake language toolchains`.

## Integration Points
It integrates into higher-level `Check*` or compiler-detection modules rather than being a public project-facing API.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs.

## Test/Build Signals
Contains `try_compile`, so configure-time probe success/failure and captured output are the primary validation signals. Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
