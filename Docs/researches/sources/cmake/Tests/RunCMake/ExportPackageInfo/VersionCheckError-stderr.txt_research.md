# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/VersionCheckError-stderr.txt

## Purpose
Captures expected diagnostic/error stream text for a negative or warning-oriented RunCMake phase. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Literal payload shape: 2 line(s), 109 character(s).
- Representative content: `CMake Error in CMakeLists\.txt:`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `ExportPackageInfo` RunCMake suite as a golden artifact for case `VersionCheckError`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/ExportPackageInfo/VersionCheckError-result.txt`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/VersionCheckError.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/ExportPackageInfo` so the harness can resolve it as the expected output for `VersionCheckError`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `VersionCheckError` in the `ExportPackageInfo` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
