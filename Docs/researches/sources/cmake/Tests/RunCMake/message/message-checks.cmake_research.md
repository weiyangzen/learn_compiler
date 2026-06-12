# Research: sources/cmake/Tests/RunCMake/message/message-checks.cmake

## Purpose
This script is a post-action verifier for the `message-checks` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `message()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `message()`.

## Dependencies
Directly referenced dependencies from the file content are `libfoo.h`, `libfoo/version.h`. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `message-checks-stderr.txt`, `message-checks-stdout.txt`. The listed suite harness invokes this case via `run_cmake_command(message-checks)` semantics. Textual references from other listed files include `RunCMakeTest.cmake`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `message-checks-stderr.txt`; expected output captured by `message-checks-stdout.txt`; post-action verification in `message-checks-stderr.txt`, `message-checks-stdout.txt`; suite entry wired through `run_cmake_command` in `RunCMakeTest.cmake`.
