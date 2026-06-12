# Research: sources/cmake/Tests/RunCMake/ExternalProject/SourceDirChange-build2-stdout.txt

## Purpose
Captures expected standard-output text for a RunCMake configure/build/test phase. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Literal payload shape: 1 line(s), 26 character(s).
- Representative content: `Download command executed`.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExternalProject` RunCMake suite as a golden artifact for case `SourceDirChange-build2`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExternalProject` so the harness can resolve it as the expected output for `SourceDirChange-build2`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `SourceDirChange-build2` in the `ExternalProject` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
