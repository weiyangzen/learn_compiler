# Research: sources/cmake/Tests/CMakeLib/testGccDepfileReader_data/deps2.txt

## Purpose
Expectation fixture for a depfile containing multiple output rules pointing at a single dependency source.

## Important APIs/Data Structures
- Rules: `foo.o` and `bar.o`.
- Dependency: `foobar.c`.

## Control Flow
- Parsed by `readPlainDepfile()` inside `testGccDepfileReader.cxx` and compared to the corresponding `.d` file.

## Dependencies
- Depfile-reader test harness.

## Integration Points
- Documents that the parser should preserve multiple rule outputs for one dependency block.

## Risks
- Minimal fixture, but it is important for multi-target depfile support.

## Test/Build Signals
- Used as a positive expectation for `deps2.d`.
