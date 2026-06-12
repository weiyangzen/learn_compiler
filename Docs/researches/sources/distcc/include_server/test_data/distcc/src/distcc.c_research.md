# Research: sources/distcc/include_server/test_data/distcc/src/distcc.c

## Purpose
Implements the distcc client program entry point, including mode detection, signal handling, logging setup, recursion protection, and dispatch to the build engine.

## Important APIs/Data Structures
- `dcc_show_usage()`: prints command usage and host-spec guidance.
- `dcc_client_signalled()` and `dcc_client_catch_signals()`: install cleanup-aware signal handling.
- `main(int argc, char **argv)`: selects explicit or masqueraded mode and calls `dcc_build_somewhere_timed`.
- Global `const char *rs_program_name = "distcc"` for `trace.c`.

## Control Flow
`main` installs signal and exit handlers, configures tracing and email logging, derives the invoked compiler name, ignores `SIGPIPE`, and checks recursion safeguards. If the executable name contains `distcc`, it handles `--help`/`--version` or finds the real compiler via `dcc_find_compiler`; otherwise it assumes masquerade mode and calls `dcc_support_masquerade`. After recursion checks it invokes `dcc_build_somewhere_timed`, then always sends any pending email log and exits through `dcc_exit`.

## Dependencies
Includes `config.h`, standard C/POSIX headers, and distcc headers `distcc.h`, `trace.h`, `exitcode.h`, `util.h`, `hosts.h`, `bulk.h`, `implicit.h`, `compile.h`, and `emaillog.h`.

## Integration Points
This is the fixture tree’s highest-level integration node, binding argument parsing, host selection, RPC/build logic, tracing, cleanup, and status-file management.

## Risks
Behavior is heavily environment- and argv-dependent. Recursive invocation protection is subtle, and `include_server` research should note that this file exercises many header relationships at once, making it valuable as a parser stress case.

## Test/Build Signals
The usage text, `--version` branch, and explicit references to cleanup hooks signal a production-derived client file rather than synthetic parser-only code.
