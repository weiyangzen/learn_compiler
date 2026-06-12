# Research: sources/distcc/src/dparent.c

## Purpose
`dparent.c` implements the standalone daemon parent process: listening socket setup, detach/pid-file behavior, no-fork servicing, and child reaping.

## Important APIs/Data Structures
- `dcc_standalone_server()`: top-level standalone daemon path.
- `dcc_reap_kids(int must_reap)`: reaps exited children and updates process-count state.
- `dcc_remove_pid()`: removes the pid file, including from signal-triggered shutdown.
- Internal helpers: `dcc_nofork_parent()`, `dcc_save_pid()`, `dcc_detach()`, and `dcc_log_child_exited()`.
- Exported globals: `dcc_nkids` and `dcc_max_kids`.

## Control Flow
`dcc_standalone_server()` opens the listening socket, enables deferred accept and close-on-exec, computes concurrency limits from CPU count or `--jobs`, optionally detaches into the background, installs signal handling, optionally registers via Avahi, records the master PID, and dispatches to either no-fork or prefork parent mode. `dcc_nofork_parent()` loops on `accept()`, services one job per accepted socket inline, and exits fatally on accept errors. `dcc_reap_kids()` loops through `waitpid()` results, updating child counts and logging exit statuses.

## Dependencies
It depends on socket-listen helpers, process-group and pid-file helpers, daemon signal handling, CPU-count discovery, job-serving code, optional GSS cleanup in error paths, and optional Avahi registration.

## Integration Points
`daemon.c` calls `dcc_standalone_server()`. Signal handling and pid-file cleanup interact with `dsignal.c`, while prefork mode and job-serving are implemented in adjacent modules outside this subset.

## Risks
This module owns process topology, so errors here affect the whole daemon. `dcc_nofork_parent()` is explicitly a debugging path and may leak. Child-count correctness depends on all forked workers following the expected lifecycle. Pid-file creation/removal is split across parent, detached child, and signal paths, which makes ordering important.

## Test/Build Signals
Useful signals are successful standalone startup, correct pid-file creation and removal, expected detachment behavior, correct `dcc_max_kids` sizing, and clean child-reaping logs under prefork load.
