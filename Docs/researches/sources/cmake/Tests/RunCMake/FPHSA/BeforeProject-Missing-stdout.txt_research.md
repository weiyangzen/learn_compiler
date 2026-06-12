# Research: sources/cmake/Tests/RunCMake/FPHSA/BeforeProject-Missing-stdout.txt

## Purpose
Captures expected standard-output text for a RunCMake configure/build/test phase. RunCMake suite for FindPackageHandleStandardArgs version, component, and naming diagnostics. Representative cases: BadFoundVar, BeforeProject-Error, BeforeProject-Missing, NameMismatch, any_version_find_0, any_version_VERSION_cache_variable.

## Important APIs/Data Structures
- Literal payload shape: 2 line(s), 157 character(s).
- Representative content: `-- Could NOT find BeforeProject \(missing: SOME_VAR\)[ ]*`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `FPHSA` RunCMake suite as a golden artifact for case `BeforeProject-Missing`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/FPHSA/BeforeProject-Missing.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/FPHSA` so the harness can resolve it as the expected output for `BeforeProject-Missing`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `BeforeProject-Missing` in the `FPHSA` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
