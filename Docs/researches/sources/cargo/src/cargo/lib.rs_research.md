# Research: sources/cargo/src/cargo/lib.rs

## Purpose
`lib.rs` is Cargo-the-library's top-level module and error-display entry point. It publishes the main submodules, re-exports common result/error/context types, and defines how fatal errors and warnings are rendered to the terminal.

## Important APIs/Data Structures
- Public modules: `core`, `diagnostics`, `ops`, `sources`, and `util`.
- Public re-exports: `CargoResult`, `CliError`, `CliResult`, `GlobalContext`, `version`, and several error marker types.
- `CARGO_ENV` is the canonical environment variable name.
- Runtime functions: `exit_with_error`, `display_error`, `display_warning_with_error`, `error_chain`, and `_display_error`.

## Control Flow
`exit_with_error` first special-cases `clap::Error`, delegating directly to clap's printer and exit code rules. Otherwise it extracts the optional inner `anyhow::Error`, sends it through `display_error`, and exits with the stored code. `display_error` prints the full visible error chain and, if any cause is tagged `InternalError`, appends notes asking for a bug report and the current Cargo version. `error_chain` filters the chain according to shell verbosity and the `VerboseError`/`AlreadyPrintedError` markers, and `_display_error` formats the top error plus indented causes.

## Dependencies
The file depends on `anyhow::Error`, `cargo_util_terminal::{Shell, Verbosity}`, `tracing::debug`, and local error utilities from `util`.

## Integration Points
Every Cargo command and library consumer ultimately reaches this file for top-level error presentation. The rest of the crate hierarchy is rooted here, and the `#[macro_use] mod macros;` import exposes helper macros crate-wide.

## Risks
Error-reporting policy is centralized here, so small changes affect every CLI path. The visibility filtering for `VerboseError` and `AlreadyPrintedError` is especially sensitive because it determines whether downstream code prints duplicate or hidden context. The `clap::Error` special case also affects process exit codes directly.

## Test/Build Signals
There are no local tests in the file. The extensive crate-level module docs are a maintenance signal, and behavior is likely protected mainly by CLI integration tests that assert error text, warning display, and exit-code handling.
