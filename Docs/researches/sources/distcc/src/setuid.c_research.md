# Research: sources/distcc/src/setuid.c

## Purpose
Drops root privileges for the distccd daemon and selects an unprivileged runtime account, preferring a dedicated `distcc` user.

## Important APIs/data structures
- Global `opt_user` defaults to `"distcc"` and can be overridden elsewhere.
- `dcc_preferred_user()` resolves the target uid/gid via `getpwnam()`, falling back to `nobody` or numeric `65534`.
- `dcc_discard_root()` performs the actual privilege drop.

## Control flow
If the process is already non-root, `dcc_discard_root()` returns immediately. Otherwise it resolves a target uid/gid, calls `setgid()`, optionally trims supplementary groups with `setgroups()`, then calls `setuid()`. It verifies privileges are actually gone, restores Linux dumpability when needed, and on Linux attempts `PR_SET_NO_NEW_PRIVS`.

## Dependencies
Uses libc passwd/group APIs, daemon configuration state, and Linux `prctl()` hooks when available.

## Integration points
This is part of daemon startup and must run before long-lived request handling. The selected uid/gid influence temp-file ownership, access to logs, and `/proc` tunables later in the process lifetime.

## Risks
Privilege dropping is platform-sensitive. Supplementary-group handling is conditional, and restoring dumpability is Linux-specific. The code assumes `setgid()` and `setuid()` permanently discard privilege as documented on typical Unix systems.

## Test/build signals
The main signal is that distccd can bind/start as root when necessary and then continues to run unprivileged. Trace output logs the final uid/gid, while failure paths return `EXIT_SETUID_FAILED`.
