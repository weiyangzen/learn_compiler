# Research: sources/cmake/Tests/RunCMake/CommandLineTar/roundtrip.cmake

## Purpose
This file is a case script in the `CommandLineTar` RunCMake suite. It encodes the exact configure-time inputs needed to reproduce one narrow command-line, policy, or generator scenario.

## Important APIs/Data Structures
The dominant commands are `if`, `endif`, `set`, `file`, `message`, `foreach`. Named helper entry points include `run_tar`, `check_magic`. Important variables or data carriers include `COMPRESS_DIR`, `FULL_COMPRESS_DIR`, `DECOMPRESS_DIR`, `FULL_DECOMPRESS_DIR`, `FULL_OUTPUT_NAME`, `CHECK_FILES`.

## Control Flow
The file spans about 124 lines and contains 11 `if()` blocks and 4 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script. The main control path is concentrated in local helper functions/macros before a short dispatch section at the end.

## Dependencies
It depends primarily on built-in CMake commands and the surrounding fixture directory. Adjacent companion files provide expected stdout/stderr/result baselines or post-check scripts. Language enablement, external tools, or generator-specific behavior may also be required depending on the commands present.

## Integration Points
This file participates in the `CommandLineTar` RunCMake suite, focusing on `cmake -E tar` archive creation/extraction behavior, compression backends, metadata options, and security checks. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CommandLineTar/RunCMakeTest.cmake`. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from whether the configured commands succeed, fail, or emit the exact diagnostics encoded by sibling `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files.
