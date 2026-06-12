# Research: sources/gcc/gcc/testsuite/gfortran.dg/diagnostic-format-sarif-1.py

## Purpose
Validates SARIF-formatted diagnostics emitted by a companion gfortran test. The file checks schema metadata, invocation status, and the serialized source location payload.

## Important APIs/Data Structures
Python callables: sarif, test_basics, test_execution_unsuccessful, test_error. Imported helpers: pytest, sarif.

## Control Flow
Pytest discovers sarif, test_basics, test_execution_unsuccessful, test_error and runs them against a SARIF object loaded from the environment fixture; each test asserts one slice of the serialized diagnostic contract.

## Dependencies
Depends on `pytest` and the local `sarif` helper module. Testsuite mode inferred from path: `compile`.

## Integration Points
The file plugs into the gfortran DejaGnu harness and is not intended for reuse outside its immediate testcase.

## Risks
Coverage is intentionally narrow and usually targets one regression or ABI edge, so unrelated frontend/runtime breakage can still go undetected.

## Test/Build Signals
Testsuite mode inferred from path: `compile`. Pytest assertions are the primary validation signal.
