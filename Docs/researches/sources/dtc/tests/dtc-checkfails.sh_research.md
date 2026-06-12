# Research: sources/dtc/tests/dtc-checkfails.sh

## Purpose
Runs `dtc`, captures its combined output, and asserts that specific warning/error checks do or do not appear in the diagnostic stream.

## Important APIs/Data Structures
- Shell-side public surface comes mostly from the script body plus sourced helpers from `testutils.sh`.
- Temporary files/logs and argv parameters are the main working state; there are no complex persistent data structures.
- External command APIs are central here: None surfaced in this file..

## Control Flow
- Parses optional `-n` groups to separate checks that must appear from checks that must be absent.
- Runs `dtc` via `verbose_run_log`, inspects the log with `grep -E`, and fails if expected diagnostics are missing or forbidden diagnostics are present.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers and tool-path variables.
- Depends on the `dtc` binary and on POSIX utilities such as `grep`, `cmp`, `rm`, and `trap`.

## Integration Points
- Invoked by `run_tests.sh` rather than by the build system directly.
- invoked directly from `tests/run_tests.sh`.

## Risks
- Diagnostic matching is regex/text based, so message wording changes can break the script without changing underlying behavior.
- The script conflates warnings and errors into the same grep surface, so diagnostic formatting consistency matters.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- Shell success/failure is expressed through `PASS`/`FAIL` from `testutils.sh`, so non-zero tool exits are part of the expected signal surface.
