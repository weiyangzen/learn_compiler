# Research: sources/cargo/src/bin/cargo/commands/owner.rs

## Purpose
This file implements `cargo owner`, which lists crate owners or mutates owner assignments on a registry.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. `OwnersOptions` is the main data structure, collecting crate name, token, registry/index choice, add/remove lists, and list mode.

## Control flow
`exec` translates CLI inputs into `OwnersOptions` and passes them directly to `ops::modify_owners`.

## Dependencies
It depends on `cargo::ops::{self, OwnersOptions}`, `cargo_credential::Secret`, and registry/index helpers from the shared command prelude.

## Integration points
It integrates with registry authentication and crate-ownership administration. Because add/remove/list all flow through one options structure, downstream ops decide whether the command is read-only or mutating.

## Risks
Registry mutations are security-sensitive, especially around token handling and accidental add/remove operations. The file does not locally enforce mutual exclusivity beyond clap, so backend expectations matter.

## Test/build signals
No inline tests are present. Typed collection of repeated add/remove values and secret-wrapping of tokens are the main local correctness signals.
