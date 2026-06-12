# Research: sources/cargo/crates/xtask-bump-check/src/main.rs

## Purpose
Provides the thin CLI entry point for `xtask-bump-check`. It initializes tracing, parses arguments, constructs Cargo's global context, and hands control to the real logic in `xtask.rs`.

## Important APIs/Data Structures
Key functions are `main` and `setup_logger`. Important types are `cargo::util::context::GlobalContext`, `cargo_util_terminal::Shell`, and the clap command returned by `xtask::cli()`.

## Control Flow
`main` sets up logging, builds the CLI, parses matches, tries to create a default `GlobalContext`, and either exits through Cargo's standard error-reporting path or delegates to `xtask::exec`. `setup_logger` installs a tracing subscriber configured from `CARGO_LOG`, uptime timestamps, and ANSI detection based on stderr terminal status.

## Dependencies
Depends on the sibling `xtask` module plus `cargo`, `cargo_util_terminal`, and tracing/tracing-subscriber.

## Integration Points
This file mirrors Cargo's own binary startup pattern so the xtask behaves like a native Cargo subcommand in logging and error presentation.

## Risks
The entry point is small but tightly coupled to Cargo's context initialization conventions. If Cargo's logger or global-context expectations change, this wrapper must stay in sync.

## Test/Build Signals
The source comments explicitly say the logger setup should stay in sync with `src/bin/cargo/main.rs`. Successful startup and Cargo-style error exits are the main signals.
