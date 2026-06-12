# Research: sources/cmake/Tests/CMakeLib/testRST.cxx

## Purpose
This file is a file-based regression test for `cmRST`. It renders a reStructuredText input file into an actual output file and bytewise compares that output to an expected golden file with line-ending awareness.

## Important APIs/Data Structures
- `cmRST`: constructed with an output stream and base directory, then invoked via `ProcessFile`.
- `cmSystemTools::GetLineFromStream`: used to compare expected and actual files while preserving end-of-line presence.
- `reportLine`: helper that formats line mismatch diagnostics.
- `cmsys::ifstream` and `std::ofstream` for file IO.

## Control Flow
- `testRST` requires exactly one argument: the directory containing test fixtures.
- It writes processed output from `testRST.rst` into `testRST.actual`.
- It opens `testRST.expect` and `testRST.actual`, then loops line-by-line until EOF, comparing line content and whether an EOL terminator was present.
- On mismatch it rewinds the actual file, prints the failing line number plus the full actual output, and returns `1`; otherwise it returns `0`.

## Dependencies
- `cmRST.h` for the parser/renderer under test.
- `cmSystemTools.h` for stream-line extraction.
- `cmsys/FStream.hxx` for portable file streams.
- Standard IO/string headers.

## Integration Points
- Consumes external fixture files located beside the test data directory passed at runtime.
- Produces a concrete output artifact `testRST.actual`, so surrounding test infrastructure can inspect failed output if needed.
- Depends on `cmRST` honoring a base directory when processing included or relative content.

## Risks
- The test is golden-file based, so any intentional formatting change in `cmRST` requires fixture updates.
- It writes `testRST.actual` in the working directory, which assumes the test runner provides a writable location and avoids collisions.
- Only a single fixture set is exercised per invocation.

## Test/Build Signals
- Returns `1` for usage errors, missing files, processing failure, or content mismatch.
- Diagnostics include exact mismatch line number, expected vs actual line/EOL state, and a dump of actual output.
- Successful completion returns `0` with no summary output.
