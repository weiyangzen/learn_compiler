# Research: sources/cmake/Tests/CMakeLib/testGccDepfileReader_data/deps7.txt

## Purpose
Expectation fixture for a depfile with multiple dependency blocks, not just multiple outputs in one block.

## Important APIs/Data Structures
- First block rules `out1`, `out2` with dependencies `in1`, `in2`.
- Second block rule `out3` with dependency `in3`.

## Control Flow
- Parsed by `readPlainDepfile()` and compared with the output of `cmReadGccDepfile` for `deps7.d`.

## Dependencies
- Consumed by the depfile-reader test harness.

## Integration Points
- Validates that the parser preserves multiple rule/dependency groups rather than flattening them.

## Risks
- Multi-block parsing bugs can be easy to miss without this fixture.

## Test/Build Signals
- Positive expectation fixture for `deps7.d`.
