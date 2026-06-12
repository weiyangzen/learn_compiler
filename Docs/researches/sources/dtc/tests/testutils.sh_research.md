# Research: sources/dtc/tests/testutils.sh

## Purpose
Provides common shell-side utilities for the DTC test harness. It normalizes PASS/FAIL output, converts signal exits into human-readable failures, resolves tool paths from `TEST_BINDIR`, and offers helpers for quiet/logged command execution.

## Important APIs/Data Structures
- Shell functions ``PASS()`, `FAIL()`, `FAIL_IF_SIGNAL()`, `verbose_run()`, `verbose_run_check()`, `verbose_run_log()`, `verbose_run_log_check()`` are the main public surface.
- Environment-derived tool variables `DTC`, `DTGET`, `DTPUT`, `FDTDUMP`, and `FDTOVERLAY` are the shared command endpoints for helper scripts.
- There are no persistent data structures; control is parameter and environment driven.

## Control Flow
- Initializes `TEST_BINDIR` defaulting to `..`, then derives tool-path variables from it.
- `verbose_run()` chooses between direct execution and fully quiet execution based on `QUIET_TEST`.
- `verbose_run_check()` and `verbose_run_log_check()` layer strict non-zero checking on top of raw execution/log capture, funneling failures through `FAIL_IF_SIGNAL()` and `FAIL()`.

## Dependencies
- Depends on POSIX shell behavior plus standard commands such as `kill`, `cat`, and redirection.
- Consumed by other listed shell scripts and by `run_tests.sh` through sourcing.

## Integration Points
- Sourced by `dtc-checkfails.sh`, `dtc-fails.sh`, `dtc-fatal.sh`, `fdtdump-runtest.sh`, `fdtget-runtest.sh`, `fdtoverlay-runtest.sh`, `fdtput-runtest.sh`, and `run_tests.sh`.
- Its PASS/FAIL text is part of the shell harness contract observed by higher-level runners.

## Risks
- Since helper functions exit the shell process on failure, callers must treat them as terminal control-flow edges.
- Tool-path derivation assumes a conventional build layout under `TEST_BINDIR`; alternate layouts need environment overrides.

## Test/Build Signals
- listed in `tests/Makefile.tests`; invoked directly from `tests/run_tests.sh`; shared helper consumed by many listed tests.
