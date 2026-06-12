# Research: sources/cargo/src/bin/cargo/commands/version.rs

## Purpose
This file implements `cargo version`, a small wrapper that prints Cargo version information through the shared version-string generator.

## Important APIs/data structures
The important APIs are `cli()` and `exec`. The key dependency is `cli::get_version_string(verbose)`.

## Control flow
`exec` checks the current verbosity level, asks `cli.rs` to build the version string, and prints it.

## Dependencies
It depends on the top-level CLI module for version-string construction and on shared CLI helpers for verbosity and output handling.

## Integration points
This command is effectively a dedicated front door to the same version-reporting logic used by the top-level `cargo --version` path.

## Risks
Risk is minimal because the file is only a delegating wrapper. The main maintenance point is keeping behavior consistent with top-level version reporting.

## Test/build signals
No inline tests are present. Correctness is signaled by successful compilation and consistent output with `cli::get_version_string`.
