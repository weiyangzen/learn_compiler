# Research: sources/gcc/libbacktrace/allocfail.sh

## Purpose
`allocfail.sh` is the driver script for the allocation-failure stress test. It systematically reruns the `allocfail` binary with injected allocator failures and checks that each sampled failure point exits with only the allowed statuses.

## Important APIs/Data Structures
- Shell variables carry the state machine: `allocs`, `step`, `i`, `passes`, `prev_status`, and `status`.
- External interface is the `./allocfail` binary:
  - `./allocfail` without arguments prints the total number of allocations.
  - `./allocfail N` simulates failure at allocation `N` and exits with status `0` or `1`.
- Uses POSIX shell control flow, arithmetic expansion, and `set -e`.

## Control Flow
- The script first hard-fails with exit `99` if `./allocfail` is missing or if the initial probe run returns an empty allocation count.
- It prints `allocs: <count>` for visibility, then iterates from `i=1` through the discovered count.
- For each sampled allocation index, it executes `./allocfail $i`, captures the exit status, and rejects any status greater than `1` as an invalid hard failure.
- Step size adapts to runtime:
  - repeated success (`status == 0`) increases `passes`
  - after ten consecutive passes, `step` is multiplied by ten
  - any failing case (`status == 1`) resets `passes` and `step` to `1`
- Whenever the status changes from the previous sample, it prints `Status changed to ... at ...`, making transition points visible in logs.

## Dependencies
- Requires a POSIX `/bin/sh` environment and an executable `allocfail` program in the current directory.
- Relies on the exit-status contract implemented by `allocfail.c`.
- Assumes integer arithmetic and shell condition syntax compatible with standard Bourne/POSIX shells.

## Integration Points
- Registered in `Makefile.in` as a `TESTS` entry with a generated `allocfail.sh.log` rule, so it runs under `make check`.
- Converts the single-point `allocfail` binary into a broad sampling test across the allocation timeline.
- Documents special successful failure points in comments, linking observed statuses to specific `libbacktrace` behaviors such as `backtrace_create_state` resilience and fallback no-allocation mode in `backtrace_full`.

## Risks
- The adaptive step algorithm improves runtime but intentionally skips many allocation indices after stable passes, so exhaustive failure injection is not performed.
- The script depends on consistent `allocfail` output and exit codes; any incidental stdout/stderr changes in the binary can break parsing or diagnosis.
- `set -e` is partially neutralized by the `if ...; status=$?; then true; fi` pattern, which is necessary here but easy to misread or break during edits.
- Exit `99` is treated as a harness-level failure distinct from test failure, so downstream tooling must preserve that meaning.

## Test/Build Signals
- Commented sample output shows the expected human-readable log pattern and highlights specific transition points worth investigating when they change.
- A clean run exits `0`; an observed exit greater than `1` is explicitly labeled “Unallowed fail”.
- Inclusion in `TESTS` rather than `check_PROGRAMS` signals it is a top-level harness script, not merely a helper executable.
