# Research: sources/cargo/src/cargo/core/compiler/crate_type.rs

## Purpose
This file defines Cargo's normalized view of Rust crate output kinds and exposes the semantic predicates used elsewhere to decide linking, metadata emission, and LTO behavior.

## Important APIs/data structures
- `CrateType`: enum covering `Bin`, `Lib`, `Rlib`, `Dylib`, `Cdylib`, `Staticlib`, `ProcMacro`, and `Other(String)`.
- Semantic helpers: `as_str`, `can_lto`, `is_linkable`, `is_dynamic`, `requires_upstream_objects`, `benefits_from_no_embed_metadata`.
- Conversions/formatting: `From<&String>`, `Display`, custom `Debug`, `serde::Serialize`.

## Control flow
There is little procedural control flow; the file is mostly a semantic dispatch table. Each helper encodes build-policy decisions. `can_lto` marks only `Bin`, `Staticlib`, and `Cdylib` as LTO-capable. `is_linkable` identifies crate types Cargo should propagate as linkable dependencies. `is_dynamic` separates shared-library outputs from static ones. `requires_upstream_objects` encodes the important distinction that `lib`/`rlib` need only metadata, while everything else requires upstream object code. `benefits_from_no_embed_metadata` determines when splitting metadata into `.rmeta` is valuable, especially for pipelined `rlib`/`dylib` builds.

## Dependencies
- Only standard formatting traits and `serde` are used directly.
- The comments reference `TargetKind` methods in the manifest layer, but this file itself stays narrowly scoped.

## Integration points
- `target_info.rs` iterates over crate types to compute emitted `FileType`s and to decide whether `.rmeta` should be added.
- `build_runner/mod.rs` uses `requires_upstream_objects` indirectly through unit methods to decide when `rmeta` is sufficient.
- LTO planning and linker behavior elsewhere depend on `can_lto`, `is_dynamic`, and `is_linkable`.

## Risks
- These boolean policies are deceptively small but sit on critical build semantics; a wrong branch can miscompile, overlink, or disable pipelining.
- `From<&String>` maps `"procmacro"` to `ProcMacro`, so callers expecting `"proc-macro"` input symmetry need to understand that normalization choice.
- `Other(String)` defaults conservatively in most predicates, which avoids over-assuming capability but may hide newer rustc crate types until explicitly modeled.

## Test/build signals
- The inline comments document why metadata splitting is useful or not for each crate type, which is a strong signal that these branches are correctness-sensitive.
- Because the file is all policy, downstream build behavior is the main test signal: changes here would ripple into artifact prediction, pipelining, and LTO selection.
