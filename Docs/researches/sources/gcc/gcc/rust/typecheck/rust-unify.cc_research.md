# Research: sources/gcc/gcc/rust/typecheck/rust-unify.cc

## Purpose
This implementation contains the actual type unification algorithm for GCC Rust. It resolves type compatibility across the `TyTy` hierarchy, performs recursive structural checks, creates inference variables when allowed, propagates successful resolutions back into the type-checking context, and emits Rust diagnostics for mismatches.

## Important APIs/Data Structures
- `unify_error_type_node()`: returns a shared `TyTy::ErrorType` instance used as the canonical failure result.
- `UnifyRules::Resolve(...)`: public entry point. It runs unification, records a `CommitSite`, optionally clones and commits successful results, and emits `E0308` mismatch diagnostics when configured.
- `UnifyRules::commit(...)`: merges reference graphs between original and resolved types, then updates `TypeCheckContext` implicit type bindings for inference vars and const inference results.
- `resolve_subtype(...)`: recursive wrapper that suppresses duplicate diagnostics after a nested failure.
- `go()`: main dispatcher. It:
  - destructures both types,
  - optionally checks trait/object bounds compatibility,
  - optionally creates inference variables for `ParamType` and const parameters,
  - unwraps const wrappers to specified underlying types when only one side is const,
  - dispatches by `lhs` kind into `expect_*`.
- Key unification handlers:
  - `expect_inference_variable`: allows general/integral/float inference vars to match compatible concrete kinds and applies primitive hints on commit.
  - `expect_adt`, `expect_tuple`, `expect_array`, `expect_slice`, `expect_reference`, `expect_pointer`: recursively unify structural children.
  - `expect_fndef`, `expect_fnptr`, `expect_closure`: compare signatures, return types, ABI, unsafety, and closure identity where applicable.
  - `expect_dyn`: checks trait-object bound counts and bound compatibility.
  - `expect_opaque`: attempts to resolve opaque aliases before comparing underlying types.
  - `expect_const`: unifies const declarations, values, inference consts, and const errors, comparing values with `operand_equal_p`.

## Control Flow
Top-level flow is:
1. `Resolve` constructs a `UnifyRules` object.
2. `go()` normalizes both operands with `destructure()`.
3. If enabled, bound compatibility is checked before normal type-kind dispatch.
4. If inference is enabled, generic params and const params can be replaced with implicit inference variables, and those events are logged in `infers`.
5. A `switch` on `ltype->get_kind()` routes to the appropriate `expect_*`.
6. Recursive comparisons use `resolve_subtype`, which re-enters `Resolve`.
7. `Resolve` appends a `CommitSite`; with `commit_flag` set, it clones the result and calls `commit`.
8. On failure and if `emit_error` remains true, a single mismatch diagnostic is emitted.

Special-case behavior worth noting:
- `NeverType` unifies with any non-infer type by returning the right-hand type.
- Placeholder unification is permissive under `infer_flag` for several non-const concrete kinds.
- Projection/projection unification is still marked `rust_unreachable()`, indicating unfinished support.
- Several comments document known gaps or compatibility hacks around function ABI/unsafety and const inference.

## Dependencies
- `rust-unify.h`: class declaration and state.
- `fold-const.h`: provides `operand_equal_p` for const-value comparison.
- `rust-tyty-util.h` and `rust-tyty.h`: concrete type hierarchy and `TyVar` utilities.
- `Analysis::Mappings` and `TypeCheckContext`: global compiler state used for reference lookup and implicit type insertion.
- GCC diagnostic/location infrastructure: `rich_location`, `line_table`, `rust_error_at`.

## Integration Points
- Central integration point for expression typing, pattern typing, generic substitution, callable matching, trait-object checks, and const generic reasoning.
- Mutates `TypeCheckContext` through `insert_implicit_type`, so later passes can observe committed inference results.
- Relies on `BaseType::destructure`, `bounds_compatible`, `is_concrete`, `clone`, `get_combined_refs`, and many per-type accessors; changes in `TyTy` behavior directly affect unification semantics.
- Produces diagnostics tied to source ranges from both operands, making it part of user-facing error reporting.

## Risks
- The algorithm is intentionally stateful: `emit_error` can be turned off during recursion, and `commit` mutates shared context. That makes debugging order-dependent failures harder.
- `expect_projection` is incomplete and explicitly unreachable for projection-vs-projection cases.
- Several `FIXME` blocks document unresolved semantic gaps:
  - param-vs-param matching ignores symbol/de Bruijn concerns,
  - function definition unification does not enforce definition identity,
  - `FnType` lacks explicit unsafety tracking in one path,
  - const-param inference setup is labeled hacky.
- `expect_const` mixes declaration resolution, inferred consts, and literal comparison; subtle ownership or aliasing mistakes here would affect const generics broadly.
- `commit` propagates through all combined refs; if a type accumulated unexpected refs, inference resolution could spread too broadly.

## Test/Build Signals
- The file emits Rust error code `E0308`, so type mismatch tests should exercise it heavily.
- Debug hooks (`rust_debug`) exist around unification and const commits, suggesting active troubleshooting support.
- Inline comments reference known failing or historically problematic tests such as `try-catch-unwind-{new,old}.rs`.
- Successful build requires the broader GCC Rust type system, GCC tree constant folding, and diagnostic runtime.
