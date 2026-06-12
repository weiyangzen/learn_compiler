# Research: sources/gcc/gcc/rust/backend/rust-compile.h

## Purpose
Declares the top-level crate compilation driver for the Rust backend.

## Important APIs/Data Structures
- `CompileCrate::Compile(HIR::Crate &crate, Context *ctx)` is the public entry point.
- Private members are `go()` for the main work loop and `add_proc_macro_symbols()` for proc-macro crate postprocessing.
- The class stores references to the active `HIR::Crate` and backend `Context`.

## Control Flow
- The interface implies a two-phase top-level flow: compile every item, then optionally emit extra crate-wide artifacts such as procedural macro metadata.
- Construction is private, so callers can only use the static facade and cannot partially drive the compilation sequence.

## Dependencies
- Depends on `rust-system.h`, `rust-hir-full.h`, and `rust-compile-context.h`.
- The class is tightly coupled to the global backend context and full-crate HIR model.

## Integration Points
- Serves as the entry point from higher-level compiler orchestration into Rust backend code generation.
- The private `add_proc_macro_symbols()` hook ties this declaration to the procedural macro support implemented elsewhere.

## Risks
- The header is small, but any expansion of crate-wide compilation phases must keep the top-level sequencing coherent here.
- Because the class owns crate-wide postprocessing, missing calls at this level can silently omit required output artifacts.

## Test/Build Signals
- API-level regressions are straightforward: linkage or signature failures around `CompileCrate::Compile`.
- Behavioral validation depends on end-to-end crate compilation, especially proc-macro crates that require the extra symbol emission path.
