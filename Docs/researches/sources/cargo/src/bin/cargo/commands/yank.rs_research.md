# Research: sources/cargo/src/bin/cargo/commands/yank.rs

## Purpose
This file implements `cargo yank`, including yank and undo-yank behavior, crate/version parsing, version validation, and registry authentication inputs.

## Important APIs/data structures
The main APIs are `cli()`, `exec`, and `resolve_crate`. Important types include `Secret` for token handling and validated SemVer version strings.

## Control flow
`exec` resolves the crate/version pair from either positional `crate@version` syntax or a separate `--version`, requires a version, and then calls `ops::yank` with token, registry/index, and undo state. `resolve_crate` handles syntax conflicts and version validation with tailored error messages.

## Dependencies
It depends on `cargo::ops`, `cargo_credential::Secret`, registry/index helpers, and `semver` for exact version parsing.

## Integration points
This command integrates with registry authentication and yank state mutation on the index. The local parsing logic is important because it normalizes the two supported input shapes before hitting the backend.

## Risks
Yanking is a high-impact registry mutation, so precise version parsing and explicit undo handling are critical. The crate/version parsing branch must also preserve the response-file convention for `@`-prefixed arguments.

## Test/build signals
There are no local tests. The strongest local signals are the explicit error paths for conflicting version inputs and the SemVer validation logic with user-facing suggestions.
