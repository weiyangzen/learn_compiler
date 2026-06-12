# Research: sources/distcc/src/daemon.c

## Purpose
`daemon.c` is the `distccd` program entry point. It parses mode and security options, establishes logging and privilege state, prepares the runtime environment, and dispatches to either inetd-style single-job service or standalone daemon mode.

## Important APIs/Data Structures
- `main(...)`: top-level distccd startup sequence.
- `dcc_setup_startup_log()`: chooses stderr or syslog logging before options are parsed.
- `dcc_should_be_inetd()`: infers inetd versus standalone mode from explicit flags or whether stdin is a socket.
- `dcc_setup_daemon_path()`: honors `DISTCCD_PATH` or reports inherited `PATH`.
- `dcc_setup_real_log()`: installs final logging to stderr, a file, or syslog.
- `dcc_set_lifetime()`: arms `alarm()` for bounded-lifetime test modes.
- `dcc_log_daemon_started(...)` and `dcc_inetd_server()`: mode-specific helpers.
- Globals exported for other modules: `rs_program_name` and `dcc_daemon_wd`.

## Control Flow
`main()` initializes startup logging, parses options, applies lifetime and niceness settings, drops privileges, switches to final logging, moves to the temp-root working directory, configures daemon `PATH`, optionally acquires GSS credentials and principal lists, initializes I/O timeouts, validates compiler masquerade safety unless insecure TCP mode is enabled, and then dispatches to inetd or standalone server code. The inetd path logs startup, optionally obtains the peer socket address, serves exactly one job, performs authentication cleanup if needed, and returns.

## Dependencies
The file depends on option parsing (`dopt.c`), privilege dropping, standalone server management (`dparent.c`/prefork code), service-job handling, timeout/logging helpers, and optional GSS/Avahi support.

## Integration Points
This file is the bridge between CLI options, daemon runtime state, and the worker/service modules. It also coordinates authentication startup and log destination setup that the rest of the daemon assumes are in place.

## Risks
The startup path has several security-sensitive gates: privilege dropping, `DISTCCD_PATH`, authentication setup, and the insecure-TCP masquerade whitelist check. The mode heuristic around stdin being a socket is pragmatic but environment dependent. Errors after partial startup can leave different logging backends or auth resources active until `dcc_exit()` runs.

## Test/Build Signals
Good signals include correct mode selection, successful privilege drop and temp-directory `chdir`, expected log destination behavior, proper rejection when compiler masquerade links are missing, and successful startup in both inetd and standalone modes.
