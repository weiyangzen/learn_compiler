# Research: sources/dtc/tests/fdtdump-runtest.sh

## Purpose
Executes `fdtdump` against a fixture and validates that output and exit status meet the harness expectation.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Executes `fdtdump` on the target file and normalizes success/failure through the sourced shell helpers.
- Its main contract is exit status plus any comparison logic in the helper body.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the corresponding command-line tool binary being built under `TEST_BINDIR`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Output-sensitive tool tests can break on benign formatting changes.
- If temporary-file handling is weak, failures can be masked by stale artifacts.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
