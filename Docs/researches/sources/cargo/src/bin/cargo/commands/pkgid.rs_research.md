# Research: sources/cargo/src/bin/cargo/commands/pkgid.rs

## Purpose
This file implements `cargo pkgid`, which resolves a user-supplied package spec into a fully qualified package identifier.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. The main output comes from `ops::pkgid`, which accepts an optional spec and returns the canonicalized package ID string.

## Control flow
`exec` loads the workspace, optionally prints available packages when `--package` is present without values, derives the spec from either positional or package flag input, resolves it through `ops::pkgid`, and prints the result.

## Dependencies
It depends on `cargo::ops`, workspace helpers from the command prelude, and `print_available_packages` for workspace UX.

## Integration points
This command integrates with workspace package resolution and Cargo’s package-ID canonicalization rules. It is often used as a diagnostic or scripting surface rather than a build action.

## Risks
Risk is low, but workspace ambiguity and the interaction between positional `spec` and `--package` selection are user-facing edge cases. The helper that prints package choices is important for reducing ambiguous failures.

## Test/build signals
There are no local tests. The main signal is whether workspace/package resolution still lines up with `ops::pkgid`.
