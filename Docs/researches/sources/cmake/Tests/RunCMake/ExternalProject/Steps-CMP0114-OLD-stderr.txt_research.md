# Research: sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-OLD-stderr.txt

## Purpose
Captures expected diagnostic/error stream text for a negative or warning-oriented RunCMake phase. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Literal payload shape: 12 line(s), 621 character(s).
- Representative content: `^CMake Warning \(deprecated\) at Steps-CMP0114-OLD\.cmake:[0-9]+ \(cmake_policy\):`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExternalProject` RunCMake suite as a golden artifact for case `Steps-CMP0114-OLD`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-OLD-build-download-check.cmake`, `sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-OLD-build-install-check.cmake`, `sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-OLD-build-test-check.cmake`, `sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-OLD-build-update-check.cmake`, `sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-OLD.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExternalProject` so the harness can resolve it as the expected output for `Steps-CMP0114-OLD`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `Steps-CMP0114-OLD` in the `ExternalProject` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
