# Research: sources/dtc/tests/fdtget-runtest.sh

## Purpose
Runs `fdtget`, captures stdout, and compares it byte-for-byte against an expected string.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Writes the expected output into a temporary file, runs `fdtget`, and uses `cmp` to compare actual stdout with the expected bytes.
- Prints the expected content when not quiet and the comparison fails.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the corresponding command-line tool binary being built under `TEST_BINDIR`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Uses bytewise comparison, so newline and formatting changes are significant.
- Expected-output strings are passed through shell quoting and `printf`, which can be fragile for edge cases.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
