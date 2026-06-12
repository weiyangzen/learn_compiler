# Research: sources/cargo/src/bin/cargo/commands/rustdoc.rs

## Purpose
This file implements `cargo rustdoc`, which builds documentation for a single package while forwarding additional arguments directly to `rustdoc`.

## Important APIs/data structures
Key APIs are `cli()` and `exec`. Important structures are `DocOptions`, `OutputFormat`, and the compile options field `target_rustdoc_args`.

## Control flow
`exec` loads the workspace, parses an optional unstable output format, constructs single-package compile options with a documentation intent that tracks whether JSON output is desired, captures trailing rustdoc args, builds `DocOptions`, and calls `ops::doc`.

## Dependencies
The file depends on `cargo::ops::{self, DocOptions, OutputFormat}` and on shared command-prelude helpers for compile options, targets, profiles, and timing flags.

## Integration points
It integrates with the rustdoc backend and with Cargo’s compile planner through `UserIntent::Doc { deps: false, json }`. The unstable `--output-format` flag also connects it to Cargo’s feature-gating system.

## Risks
Like `cargo rustc`, this command exposes low-level tool flags and is therefore sensitive to backend behavior changes. The JSON-output path is especially important because tools may depend on that mode once enabled.

## Test/build signals
No inline tests are present. The main local signals are stability gating of `--output-format`, correct compile-option construction for single-package docs, and forwarding of rustdoc args.
