# Research: sources/distcc/src/daemon.h

## Purpose
`daemon.h` is the shared declaration surface for daemon-process lifecycle, signal handling, standalone serving, and job service entry points.

## Important APIs/Data Structures
- Lifecycle and mode helpers: `dcc_set_lifetime()`, `dcc_log_daemon_started()`, `dcc_should_be_inetd()`.
- Signal hooks: `dcc_ignore_sighup()`, `dcc_daemon_catch_signals()`.
- Parent/server APIs: `dcc_standalone_server()`, `dcc_remove_pid()`, `dcc_reap_kids()`, `dcc_preforking_parent()`.
- Job-serving entry point: `dcc_service_job(...)`.
- Privilege helper: `dcc_discard_root()`.
- Exported globals: `dcc_daemon_wd`, `opt_user`, `dcc_max_kids`, `dcc_nkids`, and `dcc_master_pid`.

## Control Flow
The header has no executable logic, but it defines the coupling between `daemon.c`, `dparent.c`, `dsignal.c`, prefork logic, and service-job code.

## Dependencies
It forward-declares `struct sockaddr` and relies on other includes to provide `pid_t` and related types.

## Integration Points
Every daemon-side compilation unit in this subset imports some portion of this contract, especially startup code, signal handling, and the standalone accept loop.

## Risks
The header exposes several globals that represent shared daemon state. That keeps coordination simple but makes invariants about parent/child roles and process counts a cross-module concern rather than a localized one.

## Test/Build Signals
Build-time signal is successful linkage across daemon modules. Runtime confidence comes from integration tests that exercise signal handling, pid-file cleanup, preforking, and job-service entry through these declared APIs.
