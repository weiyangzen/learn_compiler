# Research: sources/gcc/gcc/rust/resolve/rust-name-resolution-context.cc

## Purpose
This file implements the mutable state container for the new resolver. It provides binding-layer bookkeeping, canonical-path record materialization, namespace insertion wrappers, usage mapping, and scoped push/pop operations over the persistent stacks.

## Important APIs/Data Structures
- `BindingLayer` methods: `push(...)`, `is_and_bound(...)`, `is_or_bound(...)`, `insert_ident(...)`, `merge()`, and `get_source()`.
- `CanonicalPathRecord*::as_path(...)` implementations for crate roots, normal records, lookup indirections, inherent impls, and trait impls.
- `NameResolutionContext` core methods: constructor, `insert(...)`, `insert_variant(...)`, `insert_shadowable(...)`, `insert_globbed(...)`, `map_usage(...)`, `lookup(...)`, and both `scoped(...)` overloads.

## Control Flow
Pattern binding validation happens inside `BindingLayer::merge()`: it compares alternative bindings, emits `E0408` for missing bindings across alternatives, and `E0409` for inconsistent `ref`/`mut` modes. Canonical-path records recursively build `Resolver::CanonicalPath` objects, sometimes via deferred `lookup(...)` into the usage map. `NameResolutionContext::scoped(...)` is the runtime bridge that pushes and pops value, type, and macro stacks around a callback while preserving persistent nodes.

## Dependencies
This implementation depends on the header declarations, diagnostics, `Analysis::Mappings`, and the namespace-specific stacks defined in `rust-forever-stack.h`.

## Integration Points
Every new-resolver pass mutates or reads this context. Canonical-path consumers, path resolution, binding validation, import finalization, and later read-only consumers all flow through the behavior implemented here.

## Risks
`CanonicalPathRecordLookup::as_path(...)` falls back to a dummy `XXX` segment when lookup fails, explicitly calling it a parity hack with the old resolver. The namespace-generic insertion and scoping APIs still treat labels as unsupported in several switches, showing that label handling is partly special-cased rather than fully unified.

## Test/Build Signals
This file is assertion-heavy and emits real Rust diagnostics during binding merges. There are no dedicated self-tests, so regressions likely appear as pattern-resolution or canonical-path failures in broader compiler tests.
