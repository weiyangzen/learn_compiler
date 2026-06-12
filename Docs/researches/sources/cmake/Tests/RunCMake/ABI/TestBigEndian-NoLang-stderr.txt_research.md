# Research: sources/cmake/Tests/RunCMake/ABI/TestBigEndian-NoLang-stderr.txt

## Purpose

`TestBigEndian-NoLang-stderr.txt` is an expected-output artifact for the `RunCMake/ABI` test lane. Its purpose is to pin the exact diagnostic or exit-status behavior that the `RunCMake` harness should observe.

## Important APIs and Data Structures

The file is pure fixture data rather than executable logic. Its important payload is the recorded content `^CMake Error at [^`; `]*/Modules/TestBigEndian\.cmake:[0-9]+ \(message\):`; `  TEST_BIG_ENDIAN needs either C or CXX language enabled`.

## Control Flow

There is no runtime control flow in the file itself. The surrounding test harness loads it as an oracle and compares the generated stdout, stderr, or result code against this recorded payload.

## Dependencies

The file is consumed indirectly by the harness in `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`. Its strongest dependency is exact textual stability because the tests compare literal content rather than normalized semantics.

## Integration Points

The file integrates into the `RunCMake/ABI` test lane under `sources/cmake/Tests/RunCMake/ABI`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ABI/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `C-stdout.txt`, `C.cmake`, `CMakeLists.txt`, `CUDA.cmake`, `CXX-stdout.txt`, `CXX.cmake`.

## Risks

The risk is brittleness to harmless formatting or diagnostic wording changes. Because the file acts as an expected-output oracle, even small upstream messaging differences can fail the test without indicating a real semantic regression.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`. Success is determined by exact comparison between produced output and this stored expectation.
