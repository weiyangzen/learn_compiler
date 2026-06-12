# Research: sources/distcc/src/distcc.c

## Purpose
`distcc.c` is the client CLI entry point. It interprets top-level distcc options, handles explicit versus implicit versus masqueraded invocation styles, installs signal/cleanup behavior, and delegates actual build scheduling to `compile.c`.

## Important APIs/Data Structures
- `main(...)`: the top-level client startup and dispatch routine.
- User-facing helpers: `dcc_show_usage()`, `dcc_show_hosts()`, `dcc_concurrency_level()`, and optional `dcc_gssapi_show_principal()`.
- Signal helpers: `dcc_client_signalled()` and `dcc_client_catch_signals()`.
- `dcc_free_hostlist(...)`: local cleanup helper for host-list display commands.
- Global `rs_program_name = "distcc"` for tracing.

## Control Flow
Startup installs signal handlers and `atexit()` cleanup, configures tracing and email logging, ignores `SIGPIPE`, and checks recursion safeguards. If invoked as `distcc`, it parses client-only options like `--help`, `--show-hosts`, `-j`, and `--scan-includes`, then finds the underlying compiler command. If invoked through a masquerade name like `gcc`, it trims `PATH` to avoid recursion and deep-copies the incoming argv with the basename rewritten to the real compiler name. After guarding against recursive self-invocation, it calls `dcc_build_somewhere_timed()` and then sends any deferred discrepancy email before exiting.

## Dependencies
This file depends on host-list parsing/display helpers, argument-finding logic, masquerade support, recursion safeguards, cleanup and state-file removal hooks, email logging, and the compile orchestrator.

## Integration Points
It is the front door for the entire distcc client. Output from `--show-hosts` and `-j` depends on host-list parsing elsewhere, while actual compilation flows into `compile.c`. Pump discrepancy email support is initialized here and finalized after compilation completes.

## Risks
Invocation-mode branching is subtle because explicit `distcc`, implicit compiler insertion, and masqueraded compiler names all behave differently. The client depends on `atexit()` plus signal cleanup for temp files, so abrupt termination paths matter. Any recursion safeguard mismatch could produce confusing self-invocation failures.

## Test/Build Signals
Key signals are correct handling of `--help`, `--version`, `--show-hosts`, `-j`, `--scan-includes`, explicit compiler invocation, masquerade invocation, recursion detection, and deferred email behavior after discrepancy-triggering builds.
