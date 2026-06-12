# Research: sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake

## Purpose
This file is the top-level harness for the `CompileFeatures` RunCMake directory. It orchestrates the per-case configure/build/script invocations for `NotAFeature`, `NotAFeatureGenex`, `NotAFeatureTransitive`, `NotAFeature_OriginDebug`, `NotAFeature_OriginDebugGenex`, `NotAFeature_OriginDebugTransitive`, `NotAFeature_OriginDebugCommand`, `NotEnabled`, `compiler_introspection`, `NoSupportedCFeatures`, `NoSupportedCFeaturesGenex`, `NoSupportedCxxFeatures` and defines the entry order for the suite.

## Important APIs/Data Structures
Key commands and APIs are `test_build`, `test_cmp0128_old_same_standard`, `test_cmp0128_new_extensions_opposite`, `test_cmp0128_new_no_unnecessary_flag`, `test_cmp0128_warn_match`, `test_cmp0128_warn_unset`. The file references harness variables such as `RunCMake_TEST_OPTIONS`, `RunCMake_SOURCE_DIR`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, which are the main control knobs for binary directories, output merging, and raw argument injection.

## Control Flow
The script executes 24 named test invocations through `run_cmake*` helpers. It contains 19 conditional blocks and 1 loop constructs, so case selection depends on generator, platform, tool availability, or policy state. Local helper functions shape the workflow when the suite needs repeated setup such as shared build trees or post-build assertions.

## Dependencies
It depends on the shared `RunCMake` module via `RunCMake`, `"${RunCMake_BINARY_DIR}/compiler_introspection-build/info.cmake"` and on case files that live beside it. Successful execution also depends on the host generator, toolchain, and any optional tools referenced by the individual cases.

## Integration Points
This file participates in the `CompileFeatures` RunCMake suite, probing language-standard negotiation, feature validation, policy CMP0128 behavior, and feature-cycle diagnostics. It is the file that binds case scripts, expected outputs, and post-check helpers into one executable test matrix.

## Risks
Because this harness encodes ordering and environment setup, changes here can invalidate many fixtures at once or hide regressions by skipping cases under the wrong conditions. Shared build-tree reuse is especially sensitive: stale artifacts, missing cleanup, or output-merging changes can alter downstream expectations.

## Test/Build Signals
The strongest signals are the named `run_cmake`, `run_cmake_command`, or `run_cmake_script` calls because each one maps directly to a golden-output fixture or a build-check helper. Guard conditions inside the harness also show where the suite intentionally varies by platform, generator, or optional dependency.
