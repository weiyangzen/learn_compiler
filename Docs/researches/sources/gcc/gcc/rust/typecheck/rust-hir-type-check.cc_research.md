# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check.cc

## Purpose
`rust-hir-type-check.cc` provides crate-level orchestration and selected shared type-check context behavior. In this subset it contains the top-level crate resolution entry point, lifetime resolution policy, and trait-item-to-type conversion helpers used when building trait references.

## Important APIs/Data Structures
- `TypeResolution::Resolve(HIR::Crate&)` is the crate-level driver.
- `TypeCheckContext::LifetimeResolver::resolve(...)` maps interned lifetimes to concrete `TyTy::Region` variants (static, anonymous, early-bound, late-bound, named).
- `TraitItemReference` constructors/copy operations plus:
  - `get_type_from_typealias`
  - `get_type_from_constant`
  - `get_type_from_fn`
- Shared structures include `TypeCheckContext`, `TraitReference`, substitution mappings, and function parameter/return TyTy nodes.

## Control Flow
`TypeResolution::Resolve` performs three main phases:
1. iterate all crate items and resolve them with `TypeCheckItem`;
2. if no errors, run `OverlappingImplItemPass::go()` to validate inherent impl overlap;
3. if still clean enough, call `TypeCheckContext::compute_inference_variables(true)` to finalize unresolved inference vars.

Lifetime resolution walks the current resolver stack from innermost to outermost binding, treating item/header lifetimes differently from function-body lifetimes. That distinction controls whether a region becomes early-bound, named, or late-bound.

Trait-item typing helpers lazily convert trait declarations into TyTy forms:
- trait type items become `TyVar` placeholders;
- trait constants resolve declared type and optional initializer, then unify them;
- trait functions resolve generics, where clauses, implicit self, parameters, return type, and construct a `TyTy::FnType`, mirroring ordinary function typing but without a body.

## Dependencies
- Item, expression, pattern, and struct-field type checkers.
- Name-resolution access through immutable resolution context.
- Impl-overlap checking from `rust-hir-inherent-impl-overlap.h`.

## Integration Points
This file is the transition from crate HIR to fully populated type-check context. The trait-item helper methods are used by trait-resolution infrastructure to present trait members as typed associated items during impl validation and path/type probing.

## Risks
- The crate driver short-circuits on `saw_errors()`, so some later validation phases intentionally do not run after early failures; this is good for signal quality but means some bugs only appear in cleaner compilations.
- Lifetime region classification depends on scope depth and a body/header mode bit; mistakes here would affect every borrow-sensitive type.
- Trait-item typing duplicates some ordinary function/constant logic, so semantic drift between trait declarations and concrete items is a maintenance risk.

## Test/Build Signals
The explicit post-item pass `OverlappingImplItemPass::go()` and final inference-variable computation show this is a real phase boundary in the frontend pipeline. The reuse of Rust-style errors in trait-item helpers indicates compatibility tests likely observe behavior from this orchestration layer indirectly through many different features.
