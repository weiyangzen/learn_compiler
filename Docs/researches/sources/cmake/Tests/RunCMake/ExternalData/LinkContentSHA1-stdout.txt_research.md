# Research: sources/cmake/Tests/RunCMake/ExternalData/LinkContentSHA1-stdout.txt

## Purpose
Captures expected standard-output text for a RunCMake configure/build/test phase. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Literal payload shape: 3 line(s), 167 character(s).
- Representative content: `-- Linked ToLink\.txt\.sha1 to ExternalData SHA1/114ee5dda251457fd2df63bec91d3b8db43aba58`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExternalData` RunCMake suite as a golden artifact for case `LinkContentSHA1`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/ExternalData/LinkContentSHA1.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExternalData` so the harness can resolve it as the expected output for `LinkContentSHA1`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `LinkContentSHA1` in the `ExternalData` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
