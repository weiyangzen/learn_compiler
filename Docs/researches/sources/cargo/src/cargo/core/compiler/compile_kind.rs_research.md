# Research: sources/cargo/src/cargo/core/compiler/compile_kind.rs

## Purpose
This file defines Cargo's abstraction for host versus target compilation and the canonical representation of target triples and custom JSON target specs.

## Important APIs/data structures
- `CompileKind`: either `Host` or `Target(CompileTarget)`.
- `CompileKindFallback`: controls fallback behavior when no explicit `--target` is provided.
- `CompileKind::{is_host,for_target,from_requested_targets,from_requested_targets_with_fallback,fingerprint_hash,add_target_arg}`.
- `CompileTarget`: either `Tuple(InternedString)` for built-in triples or `Json { short, path }` for custom target specs.
- `CompileTarget::{new,rustc_target,short_name,fingerprint_hash}`.

## Control flow
Requested target strings are normalized through `from_requested_targets_with_fallback`. Explicit CLI targets are converted into `CompileTarget`s, deduplicated via `BTreeSet`, and returned as `CompileKind::Target`. If no target is provided, the function either returns `Host` or resolves `build.target` config, depending on `CompileKindFallback`. The special string `host-tuple` is rewritten to the compile-time host triple.

`CompileTarget::new` splits tuple targets from `.json` specs. JSON targets require `-Zjson-target-spec`, are canonicalized to stabilize identity across relative paths, and store both the canonical full path and the file stem. `fingerprint_hash` distinguishes normal stable hashing from freshness hashing: tuple targets hash the name, while JSON targets prefer hashing file contents and fall back to the canonical path if the file cannot be read. `add_target_arg` then translates non-host kinds into the actual rustc CLI, including `-Zunstable-options` for JSON targets.

## Dependencies
- Cargo config/context: `GlobalContext`, `build_config`, `cli_unstable`.
- Utilities: `StableHasher`, `try_canonicalize`, `ProcessBuilder`.
- Cargo manifest target semantics via `Target::for_host`.
- `serde::Serialize` for external serialization.

## Integration points
- Target probing in `build_context/target_info.rs` uses `CompileKind` to decide which rustc queries to run and how to cache them.
- Metadata hashing in `build_runner/compilation_files.rs` uses `CompileKind::fingerprint_hash` to avoid JSON-path instability.
- Process launching in `compilation.rs` uses `add_target_arg` and `short_name`.
- Unit graph and dependency-platform logic use `for_target` and `is_host` to lift host-only artifacts like proc macros and build scripts.

## Risks
- Canonicalization failure or non-Unicode JSON paths produce immediate hard errors.
- JSON target identity depends on file contents for fingerprinting but not standard hashing, so callers must choose the correct hash function for the correct purpose.
- The deduplication and ordering behavior relies on `Ord` implementations of kinds/targets, which affects deterministic builds.

## Test/build signals
- The file contains explicit support for `host-tuple` substitution and `-Zjson-target-spec`, indicating coverage for unstable and config-driven target selection.
- Error paths are user-facing and precise, especially around empty targets and JSON-target gating.
- The separation between normal hashing and fingerprint hashing is a strong signal that this file is part of Cargo's cache-correctness boundary.
