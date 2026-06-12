# Research: sources/cargo/src/bin/cargo/main.rs

## Purpose
This file owns Cargo’s process entrypoint. It initializes logging/tracing, constructs the initial `GlobalContext`, handles shell completion on nightly, routes the special rustc-fix proxy path, and then hands control to `cli::main`.

## Important APIs/data structures
`main`, `setup_logger`, `chrome_layer`, `aliased_command`, `list_commands`, `third_party_subcommands`, and `execute_external_subcommand` are the key surfaces. `BUILTIN_ALIASES` defines short aliases like `b`, `c`, `d`, `r`, `t`, and `rm`.

## Control flow
Startup creates a logger and `GlobalContext`, then optionally serves shell completion requests before normal command execution. The main branch either runs the rustc-fix proxy path or the standard CLI path, and helper functions support alias resolution, command discovery, internal/external subcommand execution, and command listing.

## Dependencies
The file depends on Cargo core/runtime modules such as `features`, network/http transport support, `GlobalContext`, and `cargo::ops::fix_*`. It also uses `tracing_subscriber`, `tracing_chrome`, filesystem/path utilities, and `ProcessBuilder` for internal/external command execution.

## Integration points
It is the glue between OS process startup and the higher-level CLI module. It feeds builtin aliases into help/listing, discovers `cargo-*` binaries on the search path, re-executes Cargo for internal subcommands, and supplies alias data consumed by `cli.rs`.

## Risks
Alias lookup must reconcile string and array config formats, and command precedence is subtle because builtin commands, aliases, and external subcommands all coexist. External command execution depends on `PATH`, executable bit checks, and platform-specific logic, so discovery bugs become user-visible quickly.

## Test/build signals
The file has explicit defensive error paths around context creation, completion, and subprocess exit codes. Build-time behavior is sensitive to tracing configuration and environment variables such as `CARGO_LOG` and `CARGO_LOG_PROFILE`.
