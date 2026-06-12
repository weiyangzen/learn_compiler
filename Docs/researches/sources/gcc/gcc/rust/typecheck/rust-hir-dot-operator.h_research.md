# Research: sources/gcc/gcc/rust/typecheck/rust-hir-dot-operator.h

## Purpose
This header defines method-resolution data structures for the Rust dot operator. It sits above raw path probing and adds candidate selection, receiver adjustments, and predicate-bound handling.

## Important APIs/data structures
- `MethodCandidate` bundles a `PathProbeCandidate` with the `Adjustment` list needed to call it.
- `MethodResolver::Probe(...)` enumerates possible methods for a receiver and segment name.
- `MethodResolver::Select(...)` filters candidates by argument compatibility.
- `predicate_candidate`, `impl_item_candidate`, and `trait_item_candidate` separate candidate origins.
- `MethodResolver` inherits both `TypeCheckBase` and `AutoderefCycle`.

## Control flow
- `Probe(...)` performs autoderef/autoref search through `AutoderefCycle`.
- `Select(...)` is a later phase that checks method arity and argument coercions.
- `try_hook(...)` gives the resolver a chance to collect trait-bound predicate items for the current receiver before selection.

## Dependencies
- Depends on `rust-hir-path-probe.h`, and through that on the type-check base, HIR visitors, and trait-reference abstractions.

## Integration points
- Used directly by `TypeCheckExpr` for method calls and operator overloading.
- Also reused by autoderef-based deref overload lookup.

## Risks
- The design separates probing from argument filtering, so callers must not treat `Probe(...)` results as immediately callable.
- Candidate ordering and specialization/default-method handling are implemented outside the header, so ambiguity policy spans multiple layers.

## Test/build signals
- Correct method-call dispatch, especially with autoderef, trait bounds, and generic receivers, is the main validation signal.
