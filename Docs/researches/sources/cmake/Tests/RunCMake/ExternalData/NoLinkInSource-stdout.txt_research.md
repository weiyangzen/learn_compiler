# Research: sources/cmake/Tests/RunCMake/ExternalData/NoLinkInSource-stdout.txt

## Purpose
Captures expected standard-output text for a RunCMake configure/build/test phase. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Literal payload shape: 1 line(s), 45 character(s).
- Representative content: `-- Data reference correctly not transformed!`.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExternalData` RunCMake suite as a golden artifact for case `NoLinkInSource`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/ExternalData/NoLinkInSource-stderr.txt`, `sources/cmake/Tests/RunCMake/ExternalData/NoLinkInSource.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExternalData` so the harness can resolve it as the expected output for `NoLinkInSource`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `NoLinkInSource` in the `ExternalData` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
