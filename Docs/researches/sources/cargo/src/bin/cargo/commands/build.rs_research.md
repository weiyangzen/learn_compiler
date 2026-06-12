# Research: sources/cargo/src/bin/cargo/commands/build.rs

## Purpose
This file implements `cargo build`. It defines the command-line surface for normal package compilation and translates artifact-directory options into the shared compile configuration.

## Important APIs/data structures
The important entrypoints are `cli()` and `exec`. The key data structure is `compile_opts.build_config`, especially its `export_dir` field for `--artifact-dir`.

## Control flow
`exec` opens the workspace, builds compile options with `UserIntent::Build`, resolves `export_dir` from either CLI or config, unstable-gates artifact export, and then calls `ops::compile`.

## Dependencies
The file depends on `cargo::ops`, the shared compile-option builder from `command_prelude`, and `GlobalContext::build_config()` for fallback artifact-dir configuration. It uses the common profile, target, timing, and feature helpers exposed by the command prelude.

## Integration points
It plugs directly into Cargo’s generic compilation pipeline. The only extra integration is with the build config’s `artifact_dir` setting and the unstable `--artifact-dir` feature gate.

## Risks
The main risk is silent confusion around artifact copying versus normal target output, especially because `export_dir` is optional and unstable-gated. CLI and config precedence must also stay consistent.

## Test/build signals
This command is effectively a wrapper around `ops::compile`, so build correctness is driven by compile-option construction and artifact-dir gating. There are no inline tests in the file.
