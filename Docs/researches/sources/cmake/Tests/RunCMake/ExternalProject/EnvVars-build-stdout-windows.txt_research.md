# Research: sources/cmake/Tests/RunCMake/ExternalProject/EnvVars-build-stdout-windows.txt

## Purpose
Acts as a golden file consumed by the RunCMake harness. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Literal payload shape: 45 line(s), 1267 character(s).
- Representative content: `.*(Performing custom step for 'CustomCommand'|CustomCommand-custom).*`.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExternalProject` RunCMake suite as a golden artifact for case `EnvVars-build-stdout-windows.txt`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExternalProject` so the harness can resolve it as the expected output for `EnvVars-build-stdout-windows.txt`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `EnvVars-build-stdout-windows.txt` in the `ExternalProject` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
