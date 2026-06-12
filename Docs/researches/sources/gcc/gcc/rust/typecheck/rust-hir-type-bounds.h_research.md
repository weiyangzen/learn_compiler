# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-bounds.h

## Purpose
This header declares a probe that computes which trait bounds are satisfied for a concrete receiver type, including explicit impls and marker/builtin traits.

## Important APIs/data structures
- `TypeBoundsProbe::Probe(...)` returns `(TraitReference*, HIR::ImplBlock*)` pairs for satisfied bounds.
- `is_bound_satisfied_for_type(...)` provides a predicate-style convenience API.
- Internal helpers include `scan()`, `process_impl_block(...)`, `assemble_marker_builtins()`, `add_trait_bound(...)`, and `assemble_builtin_candidate(...)`.

## Control flow
- The probe scans impl blocks and supplements them with builtin marker traits, then exposes the resulting trait references to callers such as path probing.

## Dependencies
- Depends on `TypeCheckBase`, `rust-hir-full.h`, and `rust-tyty.h`.

## Integration points
- Used by `PathProbeType` to expose associated items from bounds that are satisfied by the receiver.
- Supports trait-based reasoning beyond explicitly stored `specified_bounds` on a type.

## Risks
- The API returns both trait and impl-block pointers, so callers must handle "bound from impl" versus "bound from marker/builtin" cases correctly.

## Test/build signals
- Signals include correct trait-bound discovery for concrete receivers and accurate exposure of associated items that come from those bounds.
