# Research: sources/cmake/Tests/RunCMake/ExportWithoutLanguage/NoLanguage-stderr.txt

## Purpose
Captures expected diagnostic/error stream text for a negative or warning-oriented RunCMake phase. RunCMake regression covering export logic in projects that do not enable a build language. Representative cases: NoLanguage.

## Important APIs/Data Structures
- Literal payload shape: 4 line(s), 208 character(s).
- Representative content: `CMake Error: CMake can not determine linker language for target: NoLanguage`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExportWithoutLanguage` RunCMake suite as a golden artifact for case `NoLanguage`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/ExportWithoutLanguage/NoLanguage-result.txt`, `sources/cmake/Tests/RunCMake/ExportWithoutLanguage/NoLanguage.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExportWithoutLanguage` so the harness can resolve it as the expected output for `NoLanguage`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `NoLanguage` in the `ExportWithoutLanguage` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
