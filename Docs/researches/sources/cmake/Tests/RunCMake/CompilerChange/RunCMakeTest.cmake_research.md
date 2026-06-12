# Research: sources/cmake/Tests/RunCMake/CompilerChange/RunCMakeTest.cmake

## Purpose
This file is the top-level harness for the `CompilerChange` RunCMake directory. It orchestrates the per-case configure/build/script invocations for `FindCompiler`, `FirstCompiler`, `SecondCompiler`, `EmptyCompiler`, `CompilerPath`, `CompilerPath` and defines the entry order for the suite.

## Important APIs/Data Structures
Key commands and APIs are `set`, `run_cmake_with_options`, `if`, `message`, `endif`, `include`. The file references harness variables such as `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_VARIANT_DESCRIPTION`, which are the main control knobs for binary directories, output merging, and raw argument injection.

## Control Flow
The script executes 6 named test invocations through `run_cmake*` helpers. It contains 3 conditional blocks and 0 loop constructs, so case selection depends on generator, platform, tool availability, or policy state. The control flow is mostly a straight-line list of case launches.

## Dependencies
It depends on the shared `RunCMake` module via `RunCMake`, `${RunCMake_BINARY_DIR}/FindCompiler-build/cc.cmake` and on case files that live beside it. Successful execution also depends on the host generator, toolchain, and any optional tools referenced by the individual cases.

## Integration Points
This file participates in the `CompilerChange` RunCMake suite, exercising cache behavior and diagnostics when the configured compiler path changes between runs. It is the file that binds case scripts, expected outputs, and post-check helpers into one executable test matrix.

## Risks
Because this harness encodes ordering and environment setup, changes here can invalidate many fixtures at once or hide regressions by skipping cases under the wrong conditions. Shared build-tree reuse is especially sensitive: stale artifacts, missing cleanup, or output-merging changes can alter downstream expectations.

## Test/Build Signals
The strongest signals are the named `run_cmake`, `run_cmake_command`, or `run_cmake_script` calls because each one maps directly to a golden-output fixture or a build-check helper. Guard conditions inside the harness also show where the suite intentionally varies by platform, generator, or optional dependency.
