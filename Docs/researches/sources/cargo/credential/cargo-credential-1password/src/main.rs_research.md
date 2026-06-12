# Research: sources/cargo/credential/cargo-credential-1password/src/main.rs

## Purpose
Implements a Cargo credential provider backed by the 1Password CLI. It supports token lookup, login/update, and logout by mapping Cargo registries to tagged 1Password Login items.

## Important APIs/Data Structures
Key types are `OnePasswordKeychain`, `OnePasswordCredential`, and JSON-mapped structs `Login`, `Field`, `ListItem`, and `Url`. Important methods include `new`, `signin`, `make_cmd`, `run_cmd`, `search`, `modify`, `create`, `get_token`, and `delete`. It implements the `cargo_credential::Credential` trait.

## Control Flow
`main` passes `OnePasswordCredential` to `cargo_credential::main`. During `perform`, arguments are parsed into optional account/vault settings, then the action dispatches to `Get`, `Login`, or `Logout`. `Get` signs in if needed, searches tagged Login items by exact registry URL, and returns the password field as a session-cached token. `Login` reads a token from Cargo, updates an existing item or creates a new one, and `Logout` deletes the matching item. All 1Password interactions shell out through `op` subprocesses.

## Dependencies
Uses the `cargo-credential` protocol types, `serde`/`serde_json` for 1Password CLI JSON output, and standard process/stdin reading APIs.

## Integration Points
Bridges Cargo's credential-provider protocol to 1Password's CLI commands like `signin`, `items list`, `item get`, `item edit`, `item create`, and `item delete`. It also relies on Cargo's `read_token` helper for interactive login handling.

## Risks
The implementation assumes exact 1Password CLI argument and JSON formats, exact URL matching, and a single matching login item per registry. Ambiguous matches are fatal, which is safer than guessing but can surprise users with duplicate entries.

## Test/Build Signals
There are no in-file tests. Runtime success is signaled by well-formed `cargo-credential` JSON responses and by successful `op` subprocess exit codes.
