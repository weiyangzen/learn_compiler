# Research: sources/gcc/fixincludes/server.c

## Purpose
`server.c` implements a persistent Bourne-shell server used by `fixincludes` to run repeated shell fragments efficiently. Instead of spawning a fresh shell for every test or fix script, it keeps one child shell alive and exchanges commands over pipes.

## Important APIs/Data Structures
- Global server state:
  `server_pair`
  `server_id`
  `server_master_pid`
  `p_cur_dir`
  timeout flag `read_pipe_timeout`
- Protocol marker:
  `z_done = "ShElL-OuTpUt-HaS-bEeN-cOmPlEtEd"`
- Public API:
  `run_shell(const char *pz_cmd)`
  `close_server(void)`
- Internal helpers:
  `load_data`
  `sig_handler`
  `server_setup`
  `find_shell`

## Control Flow
1. `run_shell` lazily starts the shell server with `proc2_fopen` if it is not running.
2. `server_setup` installs `SIGPIPE`/`SIGALRM` handlers, primes the shell with `trap : 1`, and captures the current directory.
3. `run_shell` writes a command block:
   `cd "<dir>"`, user command, blank line, `echo`, and `echo <marker>`.
4. `load_data` reads line-by-line until the marker or timeout, growing a heap buffer dynamically.
5. On timeout or pipe death, the server is closed and `run_shell` retries once.
6. `close_server` kills the server child and closes its pipes when the owning process exits or a signal path fires.

## Dependencies
- Includes `fixlib.h` and `server.h`.
- Uses `proc2_fopen` from `procopen.c`.
- Relies on POSIX signals, `alarm`, `kill`, `getcwd`, `fgets`, `fflush`, and libiberty allocation helpers.

## Integration Points
- `fixincl.c::test_test` uses `run_shell` in non-`SEPARATE_FIX_PROC` builds for shell-style applicability tests.
- `fixincl.c::do_version` uses `run_shell` as part of its self-check.
- The shell choice honors `CONFIG_SHELL`, aligning with broader build-system conventions.

## Risks
- Signal-handler logic is intentionally minimal but still tricky; the DEBUG `fprintf` note acknowledges non-async-signal-safe behavior.
- The marker protocol assumes command output will not emit the sentinel line verbatim.
- This file owns timeout behavior for shell-based fixes; an overly strict timeout can cause false failures on slow systems.

## Test/Build Signals
- `fixincl -v` explicitly exercises the shell server path.
- Runtime failures appear as “Server not running” or “CLOSING SHELL SERVER - command failure”.
- Successful shell-test-driven fixes depend on stable request/response behavior through this module.
