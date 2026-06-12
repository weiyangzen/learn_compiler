# Research: sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-test-stdout.txt

## Purpose
Captures expected standard-output text for a RunCMake configure/build/test phase. RunCMake suite for CMAKE_CROSSCOMPILING_EMULATOR behavior in add_test(), custom commands/targets, and try_run(). Representative cases: CrosscompilingEmulatorProperty, TryRun, ${case}, ${case}-build, ${case}-test, EnvCrossCompilingEmulator.

## Important APIs/Data Structures
- Literal payload shape: 68 line(s), 3276 character(s).
- Representative content: `test 1`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `CrosscompilingEmulator` RunCMake suite as a golden artifact for case `AddTest`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-NEW-check.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-NEW-test-stdout.txt`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-NEW.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-OLD-check.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-OLD-test-stdout.txt`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/CrosscompilingEmulator` so the harness can resolve it as the expected output for `AddTest`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `AddTest` in the `CrosscompilingEmulator` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
