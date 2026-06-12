# Research: sources/cmake/Tests/RunCMake/DependencyProviders/RedirectFetchContentSerial-stderr.txt

## Purpose
Captures expected diagnostic/error stream text for a negative or warning-oriented RunCMake phase. RunCMake suite for cmake_language(SET_DEPENDENCY_PROVIDER), provider forwarding, and find_package/FetchContent interception. Representative cases: BeforeProject, AfterProject, ProjectIncludeBefore, ProjectIncludeAfter, ToolchainFile, NoCommand.

## Important APIs/Data Structures
- Literal payload shape: 13 line(s), 486 character(s).
- Representative content: `CMake Error at set_provider\.cmake:[0-9]+ \(find_package\):`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `DependencyProviders` RunCMake suite as a golden artifact for case `RedirectFetchContentSerial`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/DependencyProviders/RedirectFetchContentSerial-result.txt`, `sources/cmake/Tests/RunCMake/DependencyProviders/RedirectFetchContentSerial-stdout.txt`, `sources/cmake/Tests/RunCMake/DependencyProviders/RedirectFetchContentSerial.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/DependencyProviders` so the harness can resolve it as the expected output for `RedirectFetchContentSerial`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `RedirectFetchContentSerial` in the `DependencyProviders` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
