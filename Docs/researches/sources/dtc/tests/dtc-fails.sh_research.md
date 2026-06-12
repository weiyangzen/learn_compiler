# Research: sources/dtc/tests/dtc-fails.sh

## Purpose
Runs `dtc` expecting failure and optionally output-file creation semantics, validating negative compiler scenarios.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Runs `dtc` expecting a non-zero exit and then verifies whether the output file should or should not exist depending on the first argument.
- Treats an unexpected success path as failure immediately.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the `dtc` binary and on POSIX utilities such as `grep`, `cmp`, `rm`, and `trap`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Negative tests depend on both exit code and side effects like output-file creation, which can differ across code paths.
- Loose cleanup or reused temp names could hide incorrect output-file behavior.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
