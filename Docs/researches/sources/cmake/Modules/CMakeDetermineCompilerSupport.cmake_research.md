# Research: sources/cmake/Modules/CMakeDetermineCompilerSupport.cmake

## Purpose
This function computes standardized compile-feature tables after a compiler has already been identified. It turns internal feature probes into the public `CMAKE_<lang><std>_COMPILE_FEATURES` and aggregate `CMAKE_<lang>_COMPILE_FEATURES` variables for C, C++, CUDA, and HIP.

## Important APIs/data structures
The public entry point is `cmake_determine_compiler_support(lang)`. It populates per-standard lists such as `CMAKE_C11_COMPILE_FEATURES`, `CMAKE_CXX20_COMPILE_FEATURES`, `CMAKE_CUDA23_COMPILE_FEATURES`, and `CMAKE_HIP20_COMPILE_FEATURES`; for C++ it also sets `CMAKE_CXX_COMPILER_IMPORT_STD`, `CMAKE_CXX_STDLIB_MODULES_JSON`, and an error-message variable for standard-library module import support.

## Control flow
The function dispatches on the `lang` argument, includes `Internal/FeatureTesting.cmake`, and calls the matching internal recorder function if that command exists. On success it removes duplicated inherited features from higher standards, synthesizes aggregate feature lists when needed, exports all relevant variables to the parent scope, and emits `CHECK_PASS`; on probe failure it emits `CHECK_FAIL` and returns immediately.

## Dependencies
This module depends almost entirely on helpers defined in `Internal/FeatureTesting.cmake`, especially `cmake_record_c_compile_features`, `cmake_record_cxx_compile_features`, `cmake_record_cuda_compile_features`, `cmake_record_hip_compile_features`, and `cmake_cxx_find_modules_json`. It assumes compiler identification and baseline language information are already available.

## Integration points
Generators and target-property evaluation use the resulting feature lists to validate `target_compile_features`, infer standard support, and expose C++ `import std` capabilities. The module sits after compiler detection but before project logic that reasons about language feature availability.

## Risks
The duplicate-pruning logic assumes a mostly monotonic standard hierarchy, which can misrepresent unusual vendor feature maps where a higher standard lacks a feature listed earlier. The file also trusts the internal recorder contract and the `_result` variable shape; a drift there would silently degrade all published compile-feature metadata.

## Test/build signals
During configuration the module emits `message(CHECK_START ...)`, followed by either `CHECK_PASS "done"` or `CHECK_FAIL "failed"`. Successful runs leave populated `CMAKE_<lang>_COMPILE_FEATURES` variables and, for C++, optionally non-empty `CMAKE_CXX_COMPILER_IMPORT_STD` metadata.
