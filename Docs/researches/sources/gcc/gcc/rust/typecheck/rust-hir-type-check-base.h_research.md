# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-base.h

## Purpose
This header provides the shared base class for Rust type-checking passes. It centralizes access to compiler mappings/context and exposes helper routines for generic parameters, bounds, literals, repr parsing, and common diagnostics.

## Important APIs/data structures
- `TypeCheckBase` stores shared references to `Analysis::Mappings` and `TypeCheckContext`.
- `ResolveGenericParams(...)` is the public static helper for setting up generic parameter substitutions.
- Protected helpers include `resolve_trait_path(...)`, `get_predicate_from_bound(...)`, `check_for_unconstrained(...)`, `resolve_literal(...)`, `parse_repr_options(...)`, `resolve_generic_params(...)`, and `get_marker_predicate(...)`.

## Control flow
- Derived passes construct `TypeCheckBase`, then use the protected helpers while maintaining their own visitor/control-flow state.
- Generic-parameter setup is explicitly split into a public static wrapper and an instance method that uses shared context.

## Dependencies
- Depends on `rust-hir-map.h`, `rust-hir-type-check.h`, and `rust-name-resolver.h`.

## Integration points
- Inherited by nearly every resolver/type-check pass in this subset: trait resolution, enum item checking, path probing, coercion, and expression checking.

## Risks
- Because this class is the shared foundation, any helper behavior change propagates widely.
- The base mixes mapping access, context mutation, type construction, and diagnostics, so it is powerful but highly coupled.

## Test/build signals
- Broad signal surface: generic-parameter handling, literal typing, repr parsing, bound extraction, and unconstrained-parameter diagnostics all depend on this base.
