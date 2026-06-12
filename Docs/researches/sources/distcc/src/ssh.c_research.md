# Research: sources/distcc/src/ssh.c

## Purpose
Opens a remote distccd connection through `ssh`-style transport by spawning a child tunnel process and wiring nonblocking local descriptors to its stdin/stdout.

## Important APIs/data structures
- `fd_pair()` creates a pipe or socketpair and sets both ends nonblocking.
- `dcc_run_piped_cmd()` forks, remaps the child’s stdin/stdout, and `execvp()`s the requested transport command.
- `dcc_ssh_connect()` builds the ssh command line and returns the read/write fds plus child PID.

## Control flow
`dcc_ssh_connect()` determines the transport command from the explicit argument, `DISTCC_SSH`, or default `"ssh"`, tokenizes extra `DISTCC_SSH` arguments with `strtok()`, appends user/machine/path plus `--inetd` and `--enable-tcp-insecure`, then delegates to `dcc_run_piped_cmd()`. The child makes stdin blocking but leaves stdout nonblocking to match historical ssh/rsh behavior.

## Dependencies
Uses process control, `execvp()`, nonblocking helpers from `netutil.h`, and trace/logging infrastructure.

## Integration points
This is part of remote host connection setup on the client side when distcc uses tunnel transports instead of the native TCP protocol.

## Risks
The code mutates the `DISTCC_SSH` environment string in place with `strtok()`, which is fragile. Argument capacity is capped by `max_ssh_args`. The connection looks immediately available to the caller even if remote ssh setup later fails, so I/O errors can be deferred and harder to diagnose.

## Test/build signals
Successful remote jobs over ssh and correct child PID/fd lifecycle are the practical signals. Logging of the constructed transport command helps when remote exec setup breaks.
