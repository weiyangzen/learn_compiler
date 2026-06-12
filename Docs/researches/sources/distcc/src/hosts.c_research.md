# Research: sources/distcc/src/hosts.c

## Purpose
- Implements distcc host-spec parsing, feature negotiation, randomization, and host-list construction from environment or files.

## Important APIs/Data Structures
- Major exports are `dcc_get_hostlist`, `dcc_parse_hosts`, `dcc_get_features_from_protover`, `dcc_get_protover_from_features`, `dcc_randomize_host_list`, and `dcc_free_hostdef`.
- Parsing helpers include `dcc_parse_multiplier`, `dcc_parse_options`, `dcc_parse_ssh_host`, `dcc_parse_tcp_host`, and `dcc_parse_localhost`.
- Works around `struct dcc_hostdef`, filling mode, transport, slot count, compression, preprocess location, and optional auth data.

## Control Flow
- `dcc_get_hostlist` prefers `DISTCC_HOSTS`, otherwise falls back to a user/system hosts file path and then parses the chosen text source.
- `dcc_parse_hosts` tokenizes the specification, handles comments/whitespace, dispatches to host-type-specific parsers, and optionally randomizes the resulting list.
- Feature helpers translate between protocol versions and compression/preprocessing capabilities.
- `dcc_free_hostdef` tears down one parsed host record.

## Dependencies
- Depends directly on `hosts.h`, `hostfile.c`, and `exitcode.h`.
- Uses unlisted helpers for string duplication, config paths, and optional zeroconf host injection.

## Integration Points
- This is the central bridge from user configuration to scheduler-visible host records.
- Remote compilation, locking, and execution logging all depend on the integrity of `struct dcc_hostdef` produced here.

## Risks
- The host grammar is dense and permissive, so edge-case parsing bugs can silently change scheduling behavior.
- Feature/protocol negotiation must stay synchronized with remote/server expectations.
- Randomization improves load spread but can complicate reproducibility when debugging.

## Test/Build Signals
- Large parser module with many policy branches; it merits table-driven parser tests.
- `h_hosts.c` provides a built-in smoke-test entry point for manual verification.
