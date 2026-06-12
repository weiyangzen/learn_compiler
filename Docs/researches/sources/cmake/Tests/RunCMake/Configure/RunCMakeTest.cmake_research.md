# Research: sources/cmake/Tests/RunCMake/Configure/RunCMakeTest.cmake

## Purpose
This file is the top-level harness for the `Configure` RunCMake directory. It orchestrates the per-case configure/build/script invocations for `ContinueAfterError`, `CopyFileABI`, `CustomTargetAfterError`, `RerunCMake`, `RerunCMake-build1`, `RerunCMake-build2`, `RerunCMake-build3`, `RerunCMake-build4`, `RerunCMakeNinja`, `RerunCMakeNinja-build1`, `RemoveCache`, `RemoveCache` and defines the entry order for the suite.

## Important APIs/Data Structures
Key commands and APIs are `set`, `file`, `run_cmake`, `run_cmake_command`, `if`, `endif`. The file references harness variables such as `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, `RunCMake_TEST_VARIANT_DESCRIPTION`, which are the main control knobs for binary directories, output merging, and raw argument injection.

## Control Flow
The script executes 16 named test invocations through `run_cmake*` helpers. It contains 5 conditional blocks and 0 loop constructs, so case selection depends on generator, platform, tool availability, or policy state. The control flow is mostly a straight-line list of case launches.

## Dependencies
It depends on the shared `RunCMake` module via `RunCMake` and on case files that live beside it. Successful execution also depends on the host generator, toolchain, and any optional tools referenced by the individual cases.

## Integration Points
This file participates in the `Configure` RunCMake suite, covering configure-time failure recovery, cache resets, rerun behavior, and generator-specific reconfigure flows. It is the file that binds case scripts, expected outputs, and post-check helpers into one executable test matrix.

## Risks
Because this harness encodes ordering and environment setup, changes here can invalidate many fixtures at once or hide regressions by skipping cases under the wrong conditions. Shared build-tree reuse is especially sensitive: stale artifacts, missing cleanup, or output-merging changes can alter downstream expectations.

## Test/Build Signals
The strongest signals are the named `run_cmake`, `run_cmake_command`, or `run_cmake_script` calls because each one maps directly to a golden-output fixture or a build-check helper. Guard conditions inside the harness also show where the suite intentionally varies by platform, generator, or optional dependency.
