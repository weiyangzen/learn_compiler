# Research: sources/cmake/Tests/RunCMake/DisallowedCommands/CMP0034-NEW-result.txt

## Purpose
Stores the expected numeric result code for a RunCMake phase. RunCMake policy suite checking that commands forbidden by newer policies fail with the expected diagnostics. Representative cases: ${p}-NEW.

## Important APIs/Data Structures
- Literal payload shape: 1 line(s), 2 character(s).
- Representative content: `1`.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `DisallowedCommands` RunCMake suite as a golden artifact for case `CMP0034-NEW`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/DisallowedCommands/CMP0034-NEW-stderr.txt`, `sources/cmake/Tests/RunCMake/DisallowedCommands/CMP0034-NEW.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/DisallowedCommands` so the harness can resolve it as the expected output for `CMP0034-NEW`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `CMP0034-NEW` in the `DisallowedCommands` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
- Stored result token is `1`, which the harness likely interprets as the expected configure/build/test success code.
