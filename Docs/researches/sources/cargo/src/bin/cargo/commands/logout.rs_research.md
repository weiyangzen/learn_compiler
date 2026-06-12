# Research: sources/cargo/src/bin/cargo/commands/logout.rs

## Purpose
This file implements `cargo logout`, removing locally stored registry credentials.

## Important APIs/data structures
The file is centered on `cli()` and `exec`, with `RegistryOrIndex` used to ensure the logout target is a registry configuration rather than an index URL.

## Control flow
`exec` resolves the selected registry, asserts it is not an index URL, and calls `ops::registry_logout`.

## Dependencies
It depends on `cargo::ops`, `RegistryOrIndex`, and the shared registry CLI helpers from `command_prelude`.

## Integration points
This command is the counterpart to `cargo login` and integrates with the same credential storage and registry-selection paths.

## Risks
Local logic is minimal. The main risk is relying on invariant enforcement outside this file so the `assert!` remains safe.

## Test/build signals
There are no inline tests. Correct behavior is mostly signaled by successful registry parsing and delegation to `ops::registry_logout`.
