# Research: sources/cargo/src/cargo/core/compiler/build_config.rs

## Purpose
This file defines Cargo’s core build-configuration model, including requested compilation kinds, job parallelism, output mode, compile mode enums, and high-level user intent.

## Important APIs/data structures
The central structure is `BuildConfig`, built by `BuildConfig::new`. Other important types are `MessageFormat`, `CompileMode`, and `UserIntent`, along with helpers like `emit_json`, `single_requested_kind`, and mode/intent predicate methods.

## Control flow
`BuildConfig::new` reads config and CLI inputs, derives requested compile kinds from target triples, resolves effective job parallelism with jobserver-aware warnings and `default_parallelism`, handles special negative/default job counts, unstable-gates SBOM behavior, and returns a fully initialized `BuildConfig`. The remainder of the file provides serialization, deserialization, and predicate helpers that downstream compilation planning uses to branch on build mode and user intent.

## Dependencies
It depends on compiler types like `CompileKind`, runtime config access through `GlobalContext`, `JobsConfig`, `ProcessBuilder`, `RustfixDiagnosticServer`, `InternedString`, and serde for serializing/deserializing `CompileMode`.

## Integration points
This file is foundational for the compiler pipeline: command modules populate it, `BuildContext` stores it, and downstream build planning consults its flags to decide target selection, diagnostics formatting, dry-run behavior, rustfix plumbing, exported artifacts, future-incompat reports, timings, SBOM emission, and compile-time-deps-only execution.

## Risks
Because this is a central configuration type, small changes have broad effects. Parallelism calculation, unstable SBOM behavior, the distinction between compile mode and user intent, and serialization compatibility for `CompileMode` are particularly sensitive integration points.

## Test/build signals
There are no inline tests in the inspected portion, but the file contains many typed invariants and explicit parse failures. Successful builds across many commands implicitly validate this file because nearly every compile-oriented command constructs or consumes `BuildConfig`.
