# Research: sources/dtc/tests/fdtoverlay-runtest.sh

## Purpose
Applies overlays through `fdtoverlay` and compares success or failure behavior against expected output state.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Stages temporary output paths, runs `fdtoverlay`, and compares the resulting blob or failure mode with the scenario expectation.
- Uses the common shell helper layer for logging and exit normalization.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the corresponding command-line tool binary being built under `TEST_BINDIR`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Overlay tests are sensitive to both overlay semantics and output-tree serialization.
- Failure/success expectations often depend on the exact initial fixture layout.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
