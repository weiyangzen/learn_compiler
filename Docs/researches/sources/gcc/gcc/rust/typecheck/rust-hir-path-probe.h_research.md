# Research: sources/gcc/gcc/rust/typecheck/rust-hir-path-probe.h

## Purpose
This header defines generic candidate probing for associated items reachable from a type. It is the lower-level lookup layer beneath method resolution and operator dispatch.

## Important APIs/data structures
- `PathProbeCandidate` represents enum variants, impl items, or trait items, with nested payload structs for each source kind.
- `PathProbeType::Probe(...)` searches a receiver for a named associated item.
- `ReportMultipleCandidateError` formats the standard multi-candidate diagnostic.
- `PathProbeImplTrait` narrows probing to impls of a specific trait.

## Control flow
- `Probe(...)` can independently search impl blocks and bounds, optionally ignoring mandatory trait items and optionally filtering by a specific trait `DefId`.
- The visitor interface (`visit(HIR::TypeAlias&)`, `visit(HIR::ConstantItem&)`, `visit(HIR::Function&)`) lets impl items be converted into typed candidates once the receiver/self-type check succeeds.

## Dependencies
- Depends on `TypeCheckBase`, `HIR::HIRImplVisitor`, and `rust-tyty.h`.

## Integration points
- Reused by method resolution, trait-item lookup on bounds, and operator-overload resolution.
- Candidate payloads later feed ambiguity diagnostics and name-resolution usage mapping.

## Risks
- The union-based candidate payload is compact but brittle if candidate kind and payload get out of sync.
- The interface exposes both impl-based and bound-based lookup knobs, so callers must choose the right combination for Rust semantics.

## Test/build signals
- Signals include correct discovery of enum variants, inherent impl items, trait-associated items, and qualified trait impl items.
