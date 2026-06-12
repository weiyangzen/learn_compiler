# Research: sources/distcc/src/exec.c

## Purpose
- Implements subprocess execution for distcc: file-descriptor redirection, child setup, process-group handling, waiting, timeout enforcement, and exit-status interpretation.

## Important APIs/Data Structures
- Core entry points are `dcc_redirect_fds`, `dcc_spawn_child`, `dcc_collect_child`, `dcc_critique_status`, `dcc_note_execution`, `dcc_new_pgrp`, and `dcc_reset_signal`.
- Uses `struct dcc_hostdef` for host labeling, `struct rusage` for child accounting, and raw `wait` status integers for result decoding.
- Contains a Windows/Cygwin-specific `dcc_execvp_cyg` branch plus the POSIX `dcc_execvp` path.

## Control Flow
- `dcc_spawn_child` traces the argv, forks, creates a child process group, and dispatches to `dcc_inside_child`.
- `dcc_inside_child` resets signal handling, redirects stdin/stdout/stderr if requested, and then `execvp`s the target tool.
- `dcc_collect_child` loops until the target exits, mixing `waitpid`/`wait4` with optional stderr draining and timeout-driven `killpg`/`kill`.
- `dcc_critique_status` normalizes crash, signal, and exit-code reporting into distcc-oriented diagnostics.

## Dependencies
- Internal dependencies from the listed set: `exec.h`, `lock.h`, `hosts.h`, and `exitcode.h`.
- Unlisted helpers are heavily used: tracing, argv formatting, fd redirection, environment options, and process termination wrappers.
- System dependencies include `fork`, `execvp`, `poll`, `select`, `wait4`, signals, and resource accounting.

## Integration Points
- Called by higher-level compilation flows such as remote/local compile orchestration.
- Works with host locking and host descriptions for user-visible logging.
- The timeout and stderr plumbing make it a central reliability boundary between distcc and compiler subprocesses.

## Risks
- Complex cross-platform branching increases maintenance cost.
- Timeout and signal handling can race with exiting children or partially drained stderr.
- Process-group logic is subtle; mistakes can leak grandchildren or kill the wrong group.

## Test/Build Signals
- Large implementation with explicit Windows and POSIX conditionals, so portability coverage matters.
- Logging around fork/exec/wait paths suggests failures are expected in the field and should be exercised with integration tests rather than unit-only tests.
