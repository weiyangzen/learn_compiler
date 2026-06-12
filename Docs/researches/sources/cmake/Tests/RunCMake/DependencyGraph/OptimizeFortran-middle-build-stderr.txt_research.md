# Research: sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortran-middle-build-stderr.txt

## Purpose
Captures expected diagnostic/error stream text for a negative or warning-oriented RunCMake phase. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- Literal payload shape: 1 line(s), 3 character(s).
- Representative content: `.*`.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `DependencyGraph` RunCMake suite as a golden artifact for case `OptimizeFortran-middle`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortran-middle-build-check.cmake`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortran-middle.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/DependencyGraph` so the harness can resolve it as the expected output for `OptimizeFortran-middle`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `OptimizeFortran-middle` in the `DependencyGraph` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
