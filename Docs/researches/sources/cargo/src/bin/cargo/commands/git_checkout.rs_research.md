# Research: sources/cargo/src/bin/cargo/commands/git_checkout.rs

## Purpose
This file preserves a removed command name, `cargo git-checkout`, so Cargo can present a clear deprecation/removal error instead of failing ambiguously.

## Important APIs/data structures
`cli()` defines a hidden command whose help text is overridden with a removal message. `exec` always returns an error built from the same `REMOVED` constant.

## Control flow
There is no real operational path: clap can still parse the hidden command, but execution immediately fails with a fixed message.

## Dependencies
The file only depends on the shared command prelude and `anyhow` error formatting through the `CliResult` conversion path.

## Integration points
It integrates with the builtin command registry so old invocations still hit a deterministic Cargo-owned branch. That helps preserve compatibility for error messaging even after feature removal.

## Risks
Risk is minimal because the code intentionally does nothing beyond reporting removal. The main maintenance concern is keeping the hidden command present long enough for migration without accidentally reviving behavior.

## Test/build signals
The file is effectively self-validating at compile time due to its simplicity. Runtime validation is just that help and execution both surface the removal message consistently.
