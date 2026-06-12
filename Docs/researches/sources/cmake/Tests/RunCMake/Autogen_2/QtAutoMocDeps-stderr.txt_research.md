# Research: sources/cmake/Tests/RunCMake/Autogen_2/QtAutoMocDeps-stderr.txt

## Purpose

`QtAutoMocDeps-stderr.txt` is an expected-output artifact for the `RunCMake/Autogen_2` test lane. Its purpose is to pin the exact diagnostic or exit-status behavior that the `RunCMake` harness should observe.

## Important APIs and Data Structures

The file is pure fixture data rather than executable logic. Its important payload is the recorded content `^CMake Warning \(deprecated\) at QtSubDir1/CMakeLists\.txt:[0-9]+ \(cm`; `  The OLD behavior for policy CMP0116 will be removed from a future ve`; `  of CMake\.`.

## Control Flow

There is no runtime control flow in the file itself. The surrounding test harness loads it as an oracle and compares the generated stdout, stderr, or result code against this recorded payload.

## Dependencies

The file is consumed indirectly by the harness in `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. Its strongest dependency is exact textual stability because the tests compare literal content rather than normalized semantics.

## Integration Points

The file integrates into the `RunCMake/Autogen_2` test lane under `sources/cmake/Tests/RunCMake/Autogen_2`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_2/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`, `MyWindow.cpp`, `MyWindow.h`, `QtAutoMocDeps.cmake`, `RunCMakeTest.cmake`, `app.cpp`.

## Risks

The risk is brittleness to harmless formatting or diagnostic wording changes. Because the file acts as an expected-output oracle, even small upstream messaging differences can fail the test without indicating a real semantic regression.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. Success is determined by exact comparison between produced output and this stored expectation.
