# Research: sources/gcc/gcc/rust/typecheck/rust-hir-path-probe.cc

## Purpose
This file implements receiver-based associated-item lookup. It turns a type plus a segment name into concrete candidates drawn from enum variants, inherent impls, trait impls, and active type bounds.

## Important APIs/data structures
- `PathProbeCandidate` constructors and `get_defid()` give a uniform identity layer over heterogeneous candidate sources.
- `PathProbeType::process_enum_item_for_candiates(...)`, `process_impl_items_for_candidates(...)`, `process_associated_trait_for_candidates(...)`, and `process_predicate_for_candidates(...)` implement each lookup source.
- `union_bounds(...)` and `is_receiver_generic()` support bound handling.
- `PathProbeImplTrait::process_trait_impl_items_for_candidates()` narrows probing to impls of one resolved trait.

## Control flow
- `Probe(...)` optionally checks enum variants and impl items first, then probes trait bounds from `TypeBoundsProbe` when the receiver is not generic/dynamic, then probes explicit specified bounds carried on the receiver type.
- Impl-item probing resolves the impl block self type and rejects incompatible receivers before visiting the impl item.
- Trait-item probing distinguishes impl-backed trait candidates from pure predicate candidates, and substitutes receiver-specific associated item types when the receiver is not dynamic.
- `PathProbeImplTrait` iterates only impl items from impl blocks whose resolved trait equals the requested trait reference.

## Dependencies
- Uses `TraitResolver`, `TypeBoundsProbe`, `types_compatable(...)`, mapping iteration APIs, and HIR full definitions.

## Integration points
- Supplies the raw candidate sets that `MethodResolver` later ranks and filters.
- Also underpins trait-associated item lookup outside method-call syntax.

## Risks
- `PathProbeCandidate::as_string()` is still a TODO, reducing diagnostic introspection.
- Candidate gathering is broad and map-driven, so both performance and accidental over-inclusion rely on later filtering.
- Generic receivers skip `TypeBoundsProbe` and only use specified bounds, which is correct by design but easy to misread during debugging.

## Test/build signals
- Strong signals are successful lookup of associated consts/types/functions through inherent impls, trait impls, and trait bounds, plus correct ambiguity diagnostics.
