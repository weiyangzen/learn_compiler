# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-base.cc

## Purpose
This file implements shared type-checking helpers used across the Rust front end. It handles literal typing, generic parameter setup, unconstrained-parameter detection, repr parsing, and marker-trait lookup.

## Important APIs/data structures
- `ResolveGenericParams(...)` and `resolve_generic_params(...)` populate `TyTy::SubstitutionParamMapping` entries and insert resolved params into context.
- `check_for_unconstrained(...)` traverses substitution arguments and reference types to detect unused type parameters.
- `resolve_literal(...)` maps HIR literals to builtin types, inference vars, string references, and byte-string array references with implicit const length machinery.
- `parse_repr_options(...)` converts `#[repr(...)]` attributes into `TyTy::ADTType::ReprOptions`.
- `get_marker_predicate(...)` resolves lang-item marker traits into `TyTy::TypeBoundPredicate`.

## Control flow
- Unconstrained checking memoizes results in `TypeCheckContext`, first collecting all symbols that should be constrained, then recursively walking both substitution mappings and structural types to see which ones are actually referenced.
- Literal resolution switches on literal category and builds either concrete builtin types or fresh inference variables; byte strings are special because they synthesize an implicit array length const expression and array type.
- Generic parameter resolution handles lifetime, const, and type params separately, validates foreign-item restrictions, checks default const arguments where allowed, and then does a second pass to apply type-param trait bounds.
- `parse_repr_options(...)` manually parses repr items such as `packed(n)`, `align(n)`, `C`, and integer reprs.

## Dependencies
- Uses compile-time constant folding (`Compile::HIRCompileBase::query_compile_const_expr`), `TypeCheckExpr`, `TypeCheckType`, `TraitResolver`, and mapping/context services.

## Integration points
- Expression checking depends on literal typing.
- Item/type resolution depends on generic-param setup and repr parsing.
- Trait and impl machinery depend on marker predicates and unconstrained-generic detection.

## Risks
- There are several manually synthesized implicit nodes and IDs; if mapping insertion order changes, these helpers are a likely breakage point.
- `parse_repr_options(...)` uses string parsing for nested repr forms, which is pragmatic but fragile.
- The unconstrained-parameter walk covers many structural kinds explicitly; adding new `TyTy::TypeKind` values without updating it may silently weaken diagnostics.

## Test/build signals
- Signals include correct typing of literals, correct repr interpretation for ADTs, rejection of illegal foreign generics/default const params, and emission of "unconstrained type parameter" diagnostics.
