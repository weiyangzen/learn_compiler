# Research: sources/cargo/crates/rustfix/src/lib.rs

## Purpose
Implements the public `rustfix` library API: parse rustc diagnostics into suggestions, stage source edits in memory, and apply non-conflicting suggestion sets. This is the crate's main integration layer over diagnostic parsing and transactional replacements.

## Important APIs/Data Structures
Core public types are `Filter`, `Suggestion`, `Solution`, `Snippet`, `Replacement`, and `CodeFix`. Important functions are `get_suggestions_from_json`, `collect_suggestions`, `apply_suggestions`, `CodeFix::apply`, `CodeFix::apply_solution`, `CodeFix::finish`, and `CodeFix::modified`.

## Control Flow
`get_suggestions_from_json` streams newline-delimited JSON diagnostics through serde and accumulates suggestions. `collect_suggestions` filters diagnostics by error code and applicability, converts child spans into replacements, and returns a `Suggestion` only when at least one solution has edits. `CodeFix` stages replacements via `replace::Data`, rolls back provisional edits on conflict, commits successful batches, and finally materializes UTF-8 text. `apply_suggestions` iterates suggestions in reverse order and ignores exact duplicate replacements.

## Dependencies
Uses `serde_json` streaming deserialization, `std::collections::HashSet` for code filtering, and the internal `diagnostics`, `error`, and `replace` modules. The API surface is intentionally filesystem-agnostic.

## Integration Points
This file is the central contract consumed by Cargo's fix pipeline, by the example program, and by the crate tests. It depends on `diagnostics.rs` matching rustc JSON and on `replace.rs` enforcing non-overlapping edits with commit/restore semantics.

## Risks
Suggestion collection currently assumes the useful edits live in child diagnostics and may drop diagnostics without concrete replacement text. Reverse-order application and identical-conflict suppression are pragmatic heuristics; they help known compiler behaviors but can hide ordering or deduplication assumptions if rustc starts emitting materially different suggestion sets.

## Test/Build Signals
The documented five-step workflow matches the example and test harnesses. `edge_cases.rs` validates empty/non-actionable JSON, `parse_and_replace.rs` exercises full compiler roundtrips, and `replace.rs` unit/proptest coverage backs the transactional edit engine used here.
