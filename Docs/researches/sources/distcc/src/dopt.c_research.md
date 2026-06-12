# Research: sources/distcc/src/dopt.c

## Purpose
`dopt.c` parses `distccd` command-line options and materializes them into global daemon configuration state.

## Important APIs/Data Structures
- Global option state: `arg_port`, `arg_stats`, `arg_stats_port`, `arg_max_jobs`, `opt_no_fork`, `opt_no_detach`, `opt_log_stderr`, `opt_log_level_num`, `opt_enable_tcp_insecure`, `opt_lifetime`, `arg_pid_file`, `arg_log_file`, `arg_sysroot`, and optional GSS/Avahi fields.
- `const struct poptOption options[]`: authoritative CLI option table.
- `distccd_parse_options(...)`: main parser.
- `distccd_show_usage()`: help printer.
- Optional `dcc_gssapi_show_principal()`: prints `DISTCCD_PRINCIPAL`.
- Access-control state: `opt_allowed` plus the built-in `dcc_private_networks[]` defaults.

## Control Flow
`distccd_parse_options()` loops over `poptGetNextOpt()`, applying per-option validation and side effects. It builds linked allow-list nodes for every `--allow` and auto-added private-network rule, toggles auth/list flags, validates job counts, handles direct-exit commands like help/version/show-principal, and configures debug-oriented wizard mode. If no explicit `--allow` is present for standalone mode, it implicitly enables private-network allow rules.

## Dependencies
The parser depends on `popt`, the address parser from `access.c`, daemon-mode detection from `daemon.c`, privilege/runtime globals declared in `dopt.h`, and optional GSS-related globals.

## Integration Points
`daemon.c` consumes the populated globals after parsing. Access-control and authentication setup downstream rely on `opt_allowed`, `dcc_auth_enabled`, blacklist/whitelist flags, and related option outputs from this file.

## Risks
The parser writes into many globals, which makes initialization order important and complicates reuse. Some options exit directly from inside the parser rather than returning status to the caller. The implicit `--allow-private` default is safe for common cases but changes daemon exposure based on launch mode heuristics.

## Test/Build Signals
Important signals include correct parsing of allow masks, standalone versus inetd defaults, rejection of conflicting whitelist/blacklist options, wizard-mode side effects, and expected propagation of logging, port, and authentication settings.
