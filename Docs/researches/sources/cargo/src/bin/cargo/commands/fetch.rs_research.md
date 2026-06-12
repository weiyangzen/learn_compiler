# Research: sources/cargo/src/bin/cargo/commands/fetch.rs

## Purpose
This file implements `cargo fetch`, a focused command for downloading dependency sources without building them.

## Important APIs/data structures
The command surface is minimal: `cli()` defines target selection and manifest-path support, and `exec` constructs `FetchOptions { gctx, targets }`.

## Control flow
Execution loads the workspace, gathers any requested target triples, builds `FetchOptions`, and calls `ops::fetch`. The result is ignored beyond error propagation because the command’s purpose is side effects in Cargo’s cache.

## Dependencies
It depends on `cargo::ops::{self, FetchOptions}` and the shared workspace/target parsing helpers from `command_prelude`.

## Integration points
The command integrates with Cargo’s resolver and source-fetching layers but not the build pipeline. Target selection matters because Cargo may fetch target-specific dependencies as part of the operation.

## Risks
The implementation is small, so risk is mostly in target interpretation and the assumption that fetch-only behavior remains separate from build logic. Network and registry configuration errors surface directly through `ops::fetch`.

## Test/build signals
There are no local tests. Runtime success is primarily indicated by successful workspace loading and completion of `ops::fetch` without resolver or network failures.
