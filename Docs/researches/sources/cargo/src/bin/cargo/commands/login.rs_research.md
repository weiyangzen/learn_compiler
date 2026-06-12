# Research: sources/cargo/src/bin/cargo/commands/login.rs

## Purpose
This file implements `cargo login`, which stores authentication material for a registry through Cargo’s credential-provider flow.

## Important APIs/data structures
The important APIs are `cli()` and `exec`. `RegistryOrIndex` matters because the command explicitly asserts that login targets a registry, not a raw index URL.

## Control flow
`exec` resolves the registry selection, asserts the result is not an index URL, optionally warns about deprecated positional token usage, collects trailing credential-provider args, and calls `ops::registry_login`.

## Dependencies
It depends on `cargo::ops`, `RegistryOrIndex`, and command-prelude helpers for registry selection and trailing-args parsing.

## Integration points
The command integrates with Cargo’s credential subsystem and registry configuration. Extra trailing args are passed through to the credential provider, so this file is also a bridge between CLI parsing and provider-specific behavior.

## Risks
Credential handling is security-sensitive, and the deprecated token argument must be managed carefully to avoid encouraging unsafe shell-history usage. The `assert!` on registry-vs-index relies on upstream CLI resolution to preserve invariants.

## Test/build signals
There are no inline tests. The key local signals are the deprecation warning path and the fact that registry/index parsing still prevents index-URL login attempts.
