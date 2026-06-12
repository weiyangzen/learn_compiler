# Research: sources/cargo/src/bin/cargo/cli.rs

## Purpose
This file is the primary CLI dispatcher for the Cargo binary. It parses top-level arguments, expands aliases, configures `GlobalContext`, chooses whether a command is builtin, manifest-backed, or external, and then executes it.

## Important APIs/data structures
`main(gctx)` is the top-level control path after process setup. `expand_aliases`, `configure_gctx`, and `Exec::{infer,exec}` are the core dispatch helpers. `GlobalArgs` preserves global flags that clap would otherwise discard once subcommand parsing begins.

## Control flow
`main` builds the clap command, parses args, handles special top-level flags like `-C`, `-Z help`, `--version`, `--explain`, and `--list`, and otherwise resolves a subcommand. It expands aliases recursively, configures the context, initializes git transport support, and forwards execution to a builtin command, manifest command, or external `cargo-*` executable.

## Dependencies
The file depends on clap for command definition, `cargo::util::context::GlobalContext` for runtime state, `super::commands` for builtin command lookup, and git/network helpers such as `http_handle`, `needs_custom_http_transport`, `git2`, and `git2_curl`. It also uses terminal styling/reporting utilities and `ProcessBuilder` for re-exec paths.

## Integration points
It integrates directly with every builtin command through `commands::builtin()` and `commands::builtin_exec()`. It also bridges to user aliases from config, third-party subcommands found on `PATH`, rustup toolchain completion, and manifest-script execution via `commands::run::exec_manifest_command`.

## Risks
Alias recursion, builtin-shadowing, and alias shadowing of external commands are explicitly handled but remain a user-facing source of ambiguity. `-C` and manifest-command behavior are unstable-gated, and the git owner-validation override is intentionally security-sensitive even though it is justified in comments for Cargo’s usage model.

## Test/build signals
The file has no inline tests, but it is full of compile-time clap wiring, unstable-option gates, and explicit error shaping for CLI regressions. Build behavior depends on successful integration with `GlobalContext`, external process execution, and jobserver inheritance for subprocesses.
