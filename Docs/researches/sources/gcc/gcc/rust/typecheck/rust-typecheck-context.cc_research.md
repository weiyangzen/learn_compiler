# Research: sources/gcc/gcc/rust/typecheck/rust-typecheck-context.cc

## Purpose
Implements the singleton type-checking context that acts as the Rust front end’s mutable registry for resolved types, builtins, trait references, associated-type mappings, loop/function scopes, pending operator overloads, lifetime interning, inference completion, and variance-analysis ownership.

## Important APIs/Data Structures
- Core singleton: `TypeCheckContext::get()`.
- Type tables:
  - `insert_builtin`, `lookup_builtin`, `get_builtins`
  - `insert_type`, `insert_implicit_type`, `lookup_type`, `clear_type`
  - `insert_type_by_node_id`, `lookup_type_by_node_id`
- Scope stacks:
  - `push_return_type`, `peek_return_type`, `pop_return_type`, `peek_context`
  - `block_context()`
  - `push_new_loop_context`, `push_new_while_loop_context`, `peek_loop_context`, `pop_loop_context`, `swap_head_loop_context`
- Trait and associated-item state:
  - `insert_trait_reference`, `lookup_trait_reference`
  - `insert_associated_trait_impl`, `lookup_associated_trait_impl`
  - `insert_associated_type_mapping`, `lookup_associated_type_mapping`, `clear_associated_type_mapping`
  - `insert_associated_impl_mapping`, `lookup_associated_impl_mapping_for_self`
- Call-adjustment/operator state:
  - autoderef and cast-autoderef maps
  - variant-definition map
  - operator overload and deferred operator overload tables
- Predicate/query state:
  - resolved predicate cache
  - in-progress query sets for type and trait resolution
- Lifetime support:
  - `intern_lifetime`, `lookup_lifetime`, `lookup_and_resolve_lifetime`, `intern_and_insert_lifetime`, `regions_from_generic_args`
- Inference/analysis:
  - `compute_ambigious_op_overload`, `compute_inference_variables`, `compute_infer_var`
  - `get_variance_analysis_ctx()`
- `TypeCheckContextItem` and `TypeCheckBlockContextItem` model current function/impl/trait scopes.

## Control Flow
- The singleton lazily allocates once and persists for the compiler process.
- Resolved types are indexed by both `HirId` and originating `NodeId`; builtins are additionally owned through `unique_ptr`.
- Function context is modeled as a stack of `(TypeCheckContextItem, return_type)` pairs, while loops maintain a separate stack of inferred break-value types.
- Associated type and impl maps let placeholder/projection resolution discover the concrete type or impl item that satisfies a trait member.
- Deferred operator overloads are recorded during earlier expression typing and replayed by `compute_inference_variables()` before defaulting remaining `InferType` nodes.
- Lifetime handling interns HIR lifetime names into a local index space, then asks the current lifetime resolver stack frame to convert them into `TyTy::Region`.
- `compute_infer_var()` only acts on `TypeKind::INFER`, asks the `InferType` for a default, unifies it, and overwrites the implicit type table entry with the resolved result.

## Dependencies
- Includes `rust-hir-type-check.h`, `rust-type-util.h`, and `rust-hir-type-check-expr.h`.
- Uses `Analysis::Mappings`, `TyTy` types, trait-reference structures, `Adjustment`, lifetime resolver machinery, `Resolver::types_compatable`, and `Resolver::unify_site`.

## Integration Points
- This file is the central shared state for virtually all Rust HIR and type-check passes in this subtree.
- `TyVar`, substitution, bounds, projection placeholders, operator overload resolution, and variance analysis all resolve through this context.
- `TypeCheckContextItem::get_context_type()` bridges from current HIR item scope back to the stored `TyTy::FnType`.

## Risks
- Singleton global state makes ordering and cleanup assumptions pervasive; stale mappings can leak across phases if not cleared carefully.
- Many insertion APIs assert uniqueness, so duplicated resolution of the same item can hard-fail.
- Lifetime interning rejects a user-defined `'static` parameter with `E0262`; mistakes in caller sequencing could produce confusing unresolved-lifetime errors instead.
- Inference defaulting mutates context entries in place after replaying deferred operator overloads, so hidden dependencies on pre-default `InferType` objects are fragile.

## Test/Build Signals
- No local tests.
- Build/runtime signals include successful trait/path resolution, correct loop and return typing, resolved associated types, lifetime diagnostics, and `E0282` when inference cannot be defaulted.
