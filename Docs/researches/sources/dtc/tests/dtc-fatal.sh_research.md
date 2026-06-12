# Research: sources/dtc/tests/dtc-fatal.sh

## Purpose
Runs `dtc` expecting a fatal failure path and treats success as a harness bug.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Invokes `dtc` and fails if the command returns success.
- Primarily checks hard-failure command-line or input-path cases.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the `dtc` binary and on POSIX utilities such as `grep`, `cmp`, `rm`, and `trap`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Very small harness, so its value comes entirely from the exact exit-status contract.
- If `dtc` begins returning non-fatal diagnostics differently, this script may misclassify behavior.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
