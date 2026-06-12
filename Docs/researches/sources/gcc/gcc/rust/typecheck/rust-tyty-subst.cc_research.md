# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-subst.cc

## Purpose
Implements the generic substitution engine declared in `rust-tyty-subst.h`, including HIR generic argument decoding, default type handling, const-generic value creation, inference-variable synthesis, receiver-to-`Self` mapping adaptation, and post-substitution bound/associated-type setup.

## Important APIs/Data Structures
- `SubstitutionParamMapping` methods:
  - `param_has_default_ty`, `get_default_ty`
  - `fill_param_ty(...)` for binding a param/const slot to a concrete argument and checking bounds
  - `override_context()` to overwrite the global type table with a resolved generic binding
- `SubstitutionArgumentMappings` methods for lookup, concretization checks, binding-arg storage, and substitution callbacks.
- `SubstitutionRef` core algorithms:
  - `get_mappings_from_generic_args(...)`
  - `infer_substitions(...)`
  - `adjust_mappings_for_this(...)`
  - `are_mappings_bound(...)`
  - `solve_mappings_from_receiver_for_self(...)`
  - `prepare_higher_ranked_bounds()`
  - `monomorphize()`

## Control Flow
- Parameter filling:
  - `fill_param_ty()` locates the argument by symbol, inherits bounds into infer vars, and then either clones the new param, patches a const param, or rewires a `ParamType`/`BaseGeneric` to the argument type.
  - For type params it optionally checks `bounds_compatible()` unless the param is the implicit trait `Self`.
- Generic-argument decoding:
  - Processes associated-type binding args first; rejects them unless the target supports associated bindings.
  - Checks arity against declared substitutions, accounting for inherited `used_arguments`.
  - Resolves explicit type args through `TypeCheckType::Resolve`, rejects explicit args for `impl Trait` parameters (`E0632`), and validates const/type slot alignment.
  - Resolves const args via `TypeCheckExpr::Resolve`, coerces them to the declared const generic type, constant-folds non-const expressions through `Compile::HIRCompileBase::query_compile_const_expr`, then creates `ConstValueType` entries in the type context.
  - Fills omitted trailing defaults by recursively substituting default types when necessary.
  - Produces a `SubstitutionArgumentMappings` with resolved type/const args, binding args, and regions normalized by `RegionParamList::from_subst`.
- Inference mode:
  - `infer_substitions()` creates implicit type or const inference variables for each unresolved generic slot, sharing them by symbol if reused.
- Receiver adjustment:
  - `adjust_mappings_for_this()` and `are_mappings_bound()` reconcile another substitution environment with this item’s declaration, handling inherited impl/method generic contexts.
  - `solve_mappings_from_receiver_for_self()` extracts just the unresolved `Self`-relevant mappings from a receiver ADT instantiation.
- Monomorphization:
  - `prepare_higher_ranked_bounds()` clears stale associated projections on bounds.
  - `monomorphize()` walks bound predicates on resolved params, looks up associated impl blocks, and installs associated types for concrete bindings.

## Dependencies
- Includes the substitution header plus HIR generic/type/expression checkers, `rust-substitution-mapper.h`, compile-time const evaluation support, `rust-type-util.h`, and GCC `tree` interfaces.
- Relies on `Resolver::TypeCheckContext`, `Resolver::SubstMapperInternal::Resolve`, `Resolver::coercion_site`, `Compile::Context`, and `Analysis::Mappings`.

## Integration Points
- Every substitution-bearing `TyTy` node delegates generic-arg decoding and monomorphization policy to this file.
- Trait bounds use the same machinery for associated bindings and supertrait propagation.
- Const-generic instantiation bridges directly into compile-time expression evaluation.

## Risks
- The code mixes cloning, pointer rewiring, and context mutation, so aliasing bugs are possible if shared `BaseGeneric` objects are reused unexpectedly.
- `SubstitutionArg::is_conrete()` is misspelled and semantically overloaded; callers rely on it for concrete/error checks.
- `get_argument_at()` uses `if (index > mappings.size())` rather than `>=`, so an exact `size()` index would call `at()` and throw/assert.
- Const-value insertion uses synthetic mapping values (`0`/unknown IDs), which may complicate later provenance-sensitive logic.

## Test/Build Signals
- No direct tests in this file.
- Expected signals are generic arity diagnostics (`E0107`, `E0229`, `E0747`), successful const-generic folding, correct bound checking, and working method/impl generic inheritance.
