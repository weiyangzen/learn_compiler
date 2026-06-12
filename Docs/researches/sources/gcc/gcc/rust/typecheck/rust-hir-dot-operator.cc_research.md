# Research: sources/gcc/gcc/rust/typecheck/rust-hir-dot-operator.cc

## Purpose
This file implements Rust method resolution for `receiver.method(...)`. It searches inherent impls, trait impls, and predicate-provided methods, then filters them against the actual receiver and argument types.

## Important APIs/data structures
- `MethodResolver::Probe(...)` drives receiver autoderef search.
- `assemble_inherent_impl_candidates(...)` and `assemble_trait_impl_candidates(...)` collect named method candidates from impl blocks and traits.
- `try_select_predicate_candidates(...)`, `try_select_inherent_impl_candidates(...)`, and `try_select_trait_impl_candidates(...)` perform coercion-backed receiver matching.
- `append_adjustments(...)` combines outer autoderef adjustments with later coercion adjustments.

## Control flow
- `try_hook(...)` precomputes callable items from the receiver's specified bounds, including reference-underlying bounds.
- Candidate assembly scans mappings for impl items/blocks, matches method names, checks mutability shape on raw pointers and references, and resolves trait items when an impl block inherits a method from a trait.
- `select(...)` applies Rust-like priority: predicate candidates first, non-trait inherent impls second, trait impl-block methods third, and bare trait items last.
- `Select(...)` performs the second-stage argument filter by comparing method parameter count and using `try_coercion(...)` on each supplied argument.

## Dependencies
- Uses `PathProbeCandidate`, `TraitResolver`, `TypeCheckItem`, `TypeCoercionRules`, and mapping iteration helpers.

## Integration points
- Feeds `TypeCheckExpr::visit(HIR::MethodCallExpr&)`.
- Used indirectly by operator-overload and deref-resolution logic because overloaded operators are modeled as method calls on lang-item traits.

## Risks
- Priority ordering is semantically critical; changing the sequence changes visible language behavior.
- Impl-block scanning is brute-force over mappings, so performance and accidental candidate duplication both depend on map quality.
- Reference/pointer mutability matching is partially duplicated here instead of being entirely delegated to coercion.

## Test/build signals
- Good signals include method lookup across inherent impls, trait impls, default/specialized methods, and methods exposed only through trait bounds.
- Debug logging already records candidate counts and receiver/self coercion attempts.
