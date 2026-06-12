# Research: sources/cmake/Tests/RunCMake/ARCHIVER-prefix/bad_SHELL_usage-stderr.txt

## Purpose

`bad_SHELL_usage-stderr.txt` is an expected-output artifact for the `RunCMake/ARCHIVER-prefix` test lane. Its purpose is to pin the exact diagnostic or exit-status behavior that the `RunCMake` harness should observe.

## Important APIs and Data Structures

The file is pure fixture data rather than executable logic. Its important payload is the recorded content `CMake Error at bad_SHELL_usage\.cmake:4 \(add_library\):`; `  'SHELL:' prefix is not supported as part of 'ARCHIVER:' arguments\.`; `Call Stack \(most recent call first\):`.

## Control Flow

There is no runtime control flow in the file itself. The surrounding test harness loads it as an oracle and compares the generated stdout, stderr, or result code against this recorded payload.

## Dependencies

The file is consumed indirectly by the harness in `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. Its strongest dependency is exact textual stability because the tests compare literal content rather than normalized semantics.

## Integration Points

The file integrates into the `RunCMake/ARCHIVER-prefix` test lane under `sources/cmake/Tests/RunCMake/ARCHIVER-prefix`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `ARCHIVER_expansion-ARCHIVER-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED_SHELL-check.cmake`, `ARCHIVER_expansion-ARCHIVER_SHELL-check.cmake`, `ARCHIVER_expansion-validation.cmake`, `ARCHIVER_expansion.cmake`.

## Risks

The risk is brittleness to harmless formatting or diagnostic wording changes. Because the file acts as an expected-output oracle, even small upstream messaging differences can fail the test without indicating a real semantic regression.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. Success is determined by exact comparison between produced output and this stored expectation.
