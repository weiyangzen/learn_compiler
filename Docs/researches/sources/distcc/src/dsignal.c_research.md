# Research: sources/distcc/src/dsignal.c

## Purpose
`dsignal.c` centralizes daemon-side signal policy for termination and detached operation.

## Important APIs/Data Structures
- `dcc_daemon_catch_signals()`: installs handlers for `SIGTERM`, `SIGINT`, `SIGHUP`, and `SIGALRM`.
- `dcc_ignore_sighup()`: used during detach so the daemon survives terminal hangups.
- Internal `dcc_daemon_terminate(int whichsig)`: logs termination, removes temp files and pid files, kills the process group if running in the master daemon, and re-raises the signal.
- Global `volatile pid_t dcc_master_pid`: identifies the process allowed to perform group-wide shutdown.

## Control Flow
Startup code calls `dcc_daemon_catch_signals()` after the daemon has detached or created a process group. On termination, the handler resets the signal disposition, determines whether the current process is the master, performs signal-safe temp-file cleanup, removes the pid file if appropriate, kills the whole process group from the parent, and then raises the original signal again for default handling.

## Dependencies
This file depends on temp-file cleanup hooks, pid-file removal, daemon option state, termination logging, and optional authentication globals that are noted but intentionally not cleaned up inside the signal handler because of async-signal-safety constraints.

## Integration Points
`daemon.c` and `dparent.c` install these handlers. `dcc_master_pid` is set by standalone parent startup and consulted here to distinguish parent from children.

## Risks
Signal handling is inherently constrained. The code intentionally avoids malloc-heavy auth cleanup, so some resources are leaked on fatal signal exit. Group-wide `kill(0, whichsig)` is powerful and depends on the daemon being in the correct process group.

## Test/Build Signals
Signals include correct daemon shutdown on `SIGTERM`/`SIGINT`, removal of pid files and temp files, and no unintended exit on `SIGHUP` after detach because `dcc_ignore_sighup()` was called.
