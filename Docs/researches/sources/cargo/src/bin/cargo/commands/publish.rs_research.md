# Research: sources/cargo/src/bin/cargo/commands/publish.rs

## Purpose
This file implements `cargo publish`, assembling packages and uploading them to a registry, with support for dry runs, package selection, and token-based authentication.

## Important APIs/data structures
The important APIs are `cli()` and `exec`. `PublishOpts` is the main data structure, combining token, registry/index target, verification policy, package selection, target/job settings, and dry-run state.

## Control flow
`exec` resolves registry/index context, loads the workspace, rejects embedded workspaces, wraps an optional token as a secret and warns that `--token` is deprecated, builds `PublishOpts`, and calls `ops::publish`.

## Dependencies
It depends on `cargo::ops::{self, PublishOpts}`, `cargo_credential::Secret`, workspace helpers, and package-selection completions.

## Integration points
This command integrates packaging, verification, registry authentication, and upload behavior in a single path. It shares several option shapes with `cargo package` but adds registry-facing concerns and dry-run support.

## Risks
Publishing is a high-impact action, so token handling, dirty-worktree policy, and package selection are all significant. The embedded-workspace rejection is also a hard boundary that can surprise users if workspace shape changes.

## Test/build signals
There are no local tests. The major local signals are the embedded-workspace guard, deprecated-token warning, and correct `PublishOpts` construction before delegation to `ops::publish`.
