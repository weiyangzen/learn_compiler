# Research: sources/cmake/Tests/RunCMake/ExternalData/MissingData-stderr.txt

## Purpose
Captures expected diagnostic/error stream text for a negative or warning-oriented RunCMake phase. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Literal payload shape: 15 line(s), 484 character(s).
- Representative content: `CMake Warning \(author\) at .*/Modules/ExternalData\.cmake:[0-9]+ \(message\):`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExternalData` RunCMake suite as a golden artifact for case `MissingData`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/ExternalData/MissingData-stdout.txt`, `sources/cmake/Tests/RunCMake/ExternalData/MissingData.cmake`, `sources/cmake/Tests/RunCMake/ExternalData/MissingDataWithAssociated-stderr.txt`, `sources/cmake/Tests/RunCMake/ExternalData/MissingDataWithAssociated-stdout.txt`, `sources/cmake/Tests/RunCMake/ExternalData/MissingDataWithAssociated.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExternalData` so the harness can resolve it as the expected output for `MissingData`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `MissingData` in the `ExternalData` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
