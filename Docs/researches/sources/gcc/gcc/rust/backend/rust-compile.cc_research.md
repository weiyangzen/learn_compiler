# Research: sources/gcc/gcc/rust/backend/rust-compile.cc

## Purpose
Provides top-level crate compilation orchestration and shared backend helpers for coercions, dynamic-trait-object materialization, trait item address computation, and array-capacity verification.

## Important APIs/Data Structures
- `CompileCrate::Compile(crate, ctx)` and `CompileCrate::go()` drive per-item compilation and crate-type-specific postprocessing.
- `HIRCompileBase::coercion_site` and `coercion_site1` implement backend coercions after applying autoderef adjustments from type checking.
- `HIRCompileBase::coerce_to_dyn_object` constructs a fat-pointer-like value for trait objects.
- `HIRCompileBase::compute_address_for_trait_item` finds the concrete function address for a trait item in the receiver’s satisfied impl bounds.
- `HIRCompileBase::verify_array_capacities` validates fixed-size array compatibility and emits `E0308` on mismatch.

## Control Flow
- `CompileCrate::go()` compiles every crate item with `CompileItem::compile`, then adds proc-macro symbols only when the target crate type is `PROC_MACRO`.
- `coercion_site` first applies recorded autoderef adjustments, then delegates to `coercion_site1`.
- `coercion_site1` branches by expected type kind: references and pointers recursively coerce through dereference/readdressing, arrays check equal capacities, slices allow array-to-slice unsizing, and DST coercions pass through when the incoming tree is already marked unsized.
- `coerce_to_dyn_object` probes trait bounds for the receiver, collects function addresses into a vtable array, and returns a constructor for the dynamic object record.
- `compute_address_for_trait_item` searches impl blocks satisfying the desired predicate, substitutes function types when needed, and falls back to optional trait default bodies if no concrete impl function is found.

## Dependencies
- Depends on item compilation (`rust-compile-item.h`), type lowering (`rust-compile-type.h`), substitution/unification helpers, type-bounds probing, and session target options.
- Uses `Resolver::Adjustment`, `Resolver::TypeBoundsProbe`, `Resolver::SubstMapper`, and `Resolver::unify_site`.
- Shares `Context` state with the rest of the backend for type lookups, impl/trait mappings, and proc-macro registration.

## Integration Points
- Statement lowering uses `coercion_site` for `let` initializer adaptation.
- Path resolution and trait-object code depend on `compute_address_for_trait_item` when method or vtable addresses are needed.
- Proc-macro support is wired in here through `CompileCrate::go()` calling `add_proc_macro_symbols()`.
- Type lowering from `rust-compile-type.cc` must stay aligned with the coercion logic here, especially for DST and array/slice representations.

## Risks
- Coercion logic is recursive and layout-sensitive; wrong base-type selection for references/pointers can silently generate incorrect trees.
- Trait item address computation walks impl blocks and bounds manually, which is vulnerable to subtle mismatch bugs around substitutions and supertraits.
- Array mismatch checking relies on backend type domains already being constant and well-formed; malformed types can degrade into false negatives or early returns.
- `coerce_to_dyn_object` assumes a specific dynamic-object record layout and exact vtable ordering from type-bounds probing.

## Test/Build Signals
- Key tests are autoderef coercions, array-to-slice unsizing, dyn trait coercions, trait default method fallback, and array-size mismatch diagnostics.
- Breakage here often appears as wrong implicit conversions, vtable miscalls, or backend assertions during aggregate construction.
- The proc-macro branch should also be covered with crate-type-specific integration tests, because that behavior is triggered centrally here.
