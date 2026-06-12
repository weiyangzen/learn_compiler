# Research: sources/cmake/Tests/RunCMake/CommandLineTar/RunCMakeTest.cmake

## Purpose
This file is the top-level harness for the `CommandLineTar` RunCMake directory. It orchestrates the per-case configure/build/script invocations for `${NAME}`, `without-files`, `bad-opt1`, `bad-mtime1`, `bad-from1`, `bad-from2`, `bad-from3`, `bad-from4`, `bad-from5`, `bad-file`, `bad-without-action`, `bad-wrong-flag` and defines the entry order for the suite.

## Important APIs/Data Structures
Key commands and APIs are `external_command_test`, `run_cmake`, `if`, `endif`, `else`, `set`. The file references harness variables such as none called out explicitly, which are the main control knobs for binary directories, output merging, and raw argument injection.

## Control Flow
The script executes 98 named test invocations through `run_cmake*` helpers. It contains 8 conditional blocks and 0 loop constructs, so case selection depends on generator, platform, tool availability, or policy state. Local helper functions shape the workflow when the suite needs repeated setup such as shared build trees or post-build assertions.

## Dependencies
It depends on the shared `RunCMake` module via `RunCMake` and on case files that live beside it. Successful execution also depends on the host generator, toolchain, and any optional tools referenced by the individual cases.

## Integration Points
This file participates in the `CommandLineTar` RunCMake suite, focusing on `cmake -E tar` archive creation/extraction behavior, compression backends, metadata options, and security checks. It is the file that binds case scripts, expected outputs, and post-check helpers into one executable test matrix.

## Risks
Because this harness encodes ordering and environment setup, changes here can invalidate many fixtures at once or hide regressions by skipping cases under the wrong conditions. Shared build-tree reuse is especially sensitive: stale artifacts, missing cleanup, or output-merging changes can alter downstream expectations.

## Test/Build Signals
The strongest signals are the named `run_cmake`, `run_cmake_command`, or `run_cmake_script` calls because each one maps directly to a golden-output fixture or a build-check helper. Guard conditions inside the harness also show where the suite intentionally varies by platform, generator, or optional dependency.
