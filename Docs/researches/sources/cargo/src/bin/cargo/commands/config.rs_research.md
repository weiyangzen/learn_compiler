# Research: sources/cargo/src/bin/cargo/commands/config.rs

## Purpose
This file implements the unstable `cargo config get` command for inspecting effective Cargo configuration values.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. The important data structure is `cargo_config::GetOptions`, which carries the selected key, output format, origin reporting, and merge behavior.

## Control flow
The command requires a subcommand, currently only `get`. `exec` first enforces the `unstable-options` gate for `cargo config`, then parses the `get` arguments into `GetOptions` and calls `cargo_config::get`.

## Dependencies
It depends on `cargo::ops::cargo_config` for the actual lookup/output behavior and on the shared command prelude for CLI plumbing. Format parsing is constrained by `ConfigFormat::POSSIBLE_VALUES`.

## Integration points
This command integrates directly with Cargo’s config-loading stack and exposes whether values are merged and where they originated. Because it is read-only, it is a reporting surface rather than a mutation path.

## Risks
The major risk is stability and compatibility: the whole command is unstable-gated, and presentation choices like merged versus unmerged output can easily surprise tools or users if semantics change. Unknown subcommands are treated as unreachable, so clap invariants matter.

## Test/build signals
The file has no local tests, but typed value parsers and explicit stability gates provide strong structural checks. Real validation comes from whether config lookup still matches Cargo’s runtime configuration semantics.
