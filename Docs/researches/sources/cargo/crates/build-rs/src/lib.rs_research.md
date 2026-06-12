# Research: sources/cargo/crates/build-rs/src/lib.rs

## Purpose
This is the crate root for `build-rs`. It defines crate-level documentation, internal helper macros for stability/MSRV annotations, and exposes the public `input` and `output` modules.

## Important APIs/Data Structures
- `unstable!` macro builds HTML doc snippets for nightly-only APIs when the crate feature is enabled.
- `respected_msrv!` and `requires_msrv!` macros annotate APIs with MSRV notes in generated documentation.
- Public modules are `input` and `output`; `ident` remains internal.
- Crate attributes enable `doc_auto_cfg`/`doc_cfg` in docs when `unstable` is active and suppress certain Clippy lints needed by the crate's protocol-emission design.

## Control Flow
- During compilation, feature flags control whether the unstable documentation machinery is active.
- Public API surface is assembled by re-exporting the two main modules.
- Internal identifier helpers stay private so callers interact only with higher-level typed functions.

## Dependencies
- Depends on `ident`, `input`, and `output` module files.
- The documentation macros are consumed throughout those modules.

## Integration Points
- Defines the external shape of the published `build-rs` crate.
- The lint allowances are aligned with the crate's core behavior of reading env vars and printing protocol lines.

## Risks
- The crate root is thin, so most behavioral risk sits in submodules; the main risk here is documentation drift if macro-generated stability notes fall out of sync with actual policy.

## Test/Build Signals
- Indirectly covered by the smoke-test crate and whatever docs/tests run for the workspace.
- Feature-gated docs are a signal that unstable API exposure is being documented intentionally.
