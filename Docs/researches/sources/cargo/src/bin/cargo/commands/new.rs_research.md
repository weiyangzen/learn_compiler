# Research: sources/cargo/src/bin/cargo/commands/new.rs

## Purpose
This file implements `cargo new`, creating a new Cargo package in a new directory.

## Important APIs/data structures
The important APIs are `cli()` and `exec`. Like `init.rs`, the main data structure is the options bundle produced from `args.new_options(gctx)`.

## Control flow
`exec` converts CLI arguments into package-creation options and forwards them to `ops::new`.

## Dependencies
It depends on `cargo::ops` plus the shared new-package argument helpers and registry flag wiring from the command prelude.

## Integration points
This file is a thin CLI layer over Cargo’s project scaffolding backend. It integrates with naming, edition, VCS, and registry defaults only indirectly through `ops::new`.

## Risks
Local risk is minimal because almost all semantics are delegated. The main maintenance task is keeping clap arguments aligned with what `args.new_options` and `ops::new` expect.

## Test/build signals
There are no inline tests. Successful compilation and option translation are the relevant local signals.
