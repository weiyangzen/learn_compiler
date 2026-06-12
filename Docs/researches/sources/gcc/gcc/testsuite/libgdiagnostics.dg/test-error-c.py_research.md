# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-error-c.py

## Purpose
Validates the SARIF output emitted by the C test `test-error.c`, focusing on the minimal single-error case.

## Important APIs/Data Structures
Imports `sarif_from_env` from `sarif.py` and exposes it as an autouse pytest fixture. `test_sarif_output` checks root metadata (`$schema`, `version`), first-run fields (`tool`, `invocations`, `artifacts`), and the sole `result` including `ruleId`, `level`, message text, physical location region, and source snippet.

## Control Flow
Pytest loads the SARIF fixture from `SARIF_PATH`, then runs a single test function that performs a sequence of direct dictionary assertions. The checks proceed from coarse metadata to precise location coordinates.

## Dependencies
Depends on `pytest`, `sarif.py`, and the emitted SARIF shape produced by `test-error.c`.

## Integration Points
This file is launched from the C test through the `run-sarif-pytest` dg-final directive. Its expectations encode the contract between libgdiagnostics SARIF emission and the testsuite.

## Risks
The test is intentionally brittle to schema/version changes, tool naming changes, timestamp/invocation shape changes, or differences in how GCC reports end columns and snippet text. It assumes exactly one run, one invocation, one artifact, and one result.

## Test/Build Signals
Passing means the basic SARIF pipeline includes valid metadata, artifact capture, and location mapping for a hard error. Failures localize whether the regression is at document metadata level or result-location level.
