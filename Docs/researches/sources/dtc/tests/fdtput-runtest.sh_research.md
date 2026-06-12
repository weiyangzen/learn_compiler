# Research: sources/dtc/tests/fdtput-runtest.sh

## Purpose
Runs `fdtput`, then re-reads or compares the modified blob/output to ensure the mutation path behaved as expected.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Runs `fdtput` with a scenario-defined mutation, then checks the modified result through later reads/comparisons.
- Like the other shell helpers, it uses temporary files and strict exit checking.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the corresponding command-line tool binary being built under `TEST_BINDIR`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Mutation tests can be sensitive to prior file state if cleanup is incomplete.
- Round-trip validation depends on both `fdtput` behavior and the follow-up read/check path.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
