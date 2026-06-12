# Research: sources/bison/examples/c++/calc++/calc++.test

## Purpose
This shell test script validates observable `calc++` behavior: arithmetic evaluation, variable assignment, syntax diagnostics, tab-aware locations, LAC-dependent messages, and range checking for oversized integers. It is the acceptance test for the example executable rather than a unit test of individual classes.

## Important APIs/Data Structures
Its main interface is the shared `run` function supplied by `sources/bison/examples/test`. The script prepares an `input` file for each scenario, then calls `run` with expected exit status, expected output, and optional parser flags such as `-p` for debug traces or `-noerr` to suppress stderr comparisons.

## Control Flow
The script executes sequentially: create input, invoke the harness, compare output, and move to the next scenario. Early cases cover successful computation, later cases cover syntax errors at end of input, literal tab handling in locations, weaker expectations under LAC, and integer overflow reporting.

## Dependencies
It depends on the generic example harness, on a built `calc++` executable in the expected examples directory layout, and on the parser behavior encoded by the corresponding grammar and scanner. The exact stderr strings also depend on location tracking and error-report formatting staying stable.

## Integration Points
The file integrates directly with `sources/bison/examples/c++/calc++/local.mk`, which adds it to `TESTS`, and indirectly with the generated parser/scanner because it exercises both semantic evaluation and diagnostics. It is also a concrete consumer of the harness's `run` protocol.

## Risks
The tests are brittle by design around wording and source locations, so parser message changes can break them even when semantics remain correct. They also assume deterministic tab-column accounting and exact overflow diagnostics.

## Test/Build Signals
The clearest signals are the expected numeric outputs `1`, `7`, and `9`, plus specific failing cases that must exit with status `1` and emit stable syntax or range messages. The use of `-p` shows that debug-trace mode is expected to remain runnable.
