# Research: sources/cmake/Utilities/cmcurl/CMake/Macros.cmake

## Purpose
This file defines shared CMake macros and helper functions used across the cmcurl configuration and test setup. It centralizes reusable logic for feature probes, dependency options, library path handling, and clang-tidy test target generation.

## Important APIs/Data Structures
Notable helpers are `check_include_file_concat_curl`, `curl_internal_test`, `curl_dependency_option`, `curl_required_libpaths`, `curl_prefill_type_size`, `curl_collect_target_compile_options`, `curl_add_clang_tidy_test_target`, and `curl_collect_target_link_options`. Shared mutable variables include `CURL_INCLUDES`, `CURL_TEST_DEFINES`, `_definitions`, `_includes`, `_incsys`, `_options`, `_libdirs`, and `_libs`.

## Control Flow
The macros mostly mutate CMake cache or directory-scope variables. `curl_internal_test` drives `try_compile()` against `CurlTests.c` and caches the result. `curl_dependency_option` implements the project’s `AUTO`/`ON`/`OFF` dependency pattern. The clang-tidy helper recursively gathers compile definitions, include dirs, options, and source paths, then assembles a custom target that runs the configured tidy executable with a compiler command line approximating the real build.

## Dependencies
It depends on core CMake modules and variables such as `check_include_files`, `try_compile`, implicit include directories, compiler target/sysroot settings, and project-level options like `CURL_CLANG_TIDY`.

## Integration Points
`CurlTests.c` is directly referenced by `curl_internal_test`, and `OtherTests.cmake` complements the same feature-detection layer. Dependency find-modules and test targets elsewhere in cmcurl can reuse these helpers rather than reimplementing discovery or tooling logic.

## Risks
Several helpers rely on mutable global variables and recursive target-property walking, so ordering and scope matter. The clang-tidy command reconstruction is necessarily approximate and can drift from the true compile command if new property types or generator expressions are introduced.

## Test/Build Signals
This file drives many configure-time signals by producing cached test results and optional clang-tidy targets. If these macros break, the effects will usually surface as broad configuration regressions rather than isolated failures.
