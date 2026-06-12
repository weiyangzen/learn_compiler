# Research: sources/cmake/Tests/RunCMake/Emscripten/C-CheckTypeSize-stdout.txt

## Purpose
Captures expected standard-output text for a RunCMake configure/build/test phase. RunCMake suite for Emscripten platform behavior, try_run/enable_language handling, and linker feature mapping. Representative cases: ${case}, ${case}-build, ${test}-${subtest}-build, C-enable, C-WHOLE_ARCHIVE, C-CheckTypeSize.

## Important APIs/Data Structures
- Literal payload shape: 2 line(s), 54 character(s).
- Representative content: `-- SIZEOF_INT='[1-9][0-9]*'`.
- Content includes regex-style escaping or category tags, so matching likely depends on exact harness comparison semantics rather than free-form text.

## Control Flow
There is no executable control flow in the file itself; the harness produces a stream or exit code, then compares that runtime artifact against this static expectation. The effective branch point is in the sibling `.cmake` driver that decides whether this file is used for configure, build, or test verification.

## Dependencies
- Consumed by the `Emscripten` RunCMake suite as a golden artifact for case `C-CheckTypeSize`.
- Closely coupled to sibling case files such as `sources/cmake/Tests/RunCMake/Emscripten/C-CheckTypeSize.cmake`.

## Integration Points
- Matched by filename convention (`*-stdout.txt`, `*-stderr.txt`, or `*-result.txt`) rather than by a direct import mechanism.
- Sits beside scenario scripts in `sources/cmake/Tests/RunCMake/Emscripten` so the harness can resolve it as the expected output for `C-CheckTypeSize`.

## Risks
- Golden output files are intentionally brittle: path separators, whitespace, quoting, and generator wording changes can break the comparison even when behavior is functionally acceptable.
- Short payloads can under-specify a failure mode if the harness only validates a subset of the real stream.

## Test/Build Signals
- Filename marks it as a comparison target for `C-CheckTypeSize` in the `Emscripten` suite.
- Presence under `Tests/RunCMake` indicates automated regression use rather than hand-run documentation.
