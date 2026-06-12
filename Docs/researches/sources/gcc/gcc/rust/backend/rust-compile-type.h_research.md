# Research: sources/gcc/gcc/rust/backend/rust-compile-type.h

## Purpose
Declares the Rust-backend type compiler that lowers semantic `TyTy` types to GCC `tree` types.

## Important APIs/Data Structures
- `TyTyResolveCompile::compile(Context *ctx, const TyTy::BaseType *ty, bool trait_object_mode = false)` is the central API.
- `get_unit_type` exposes the cached backend unit type.
- Visitor overrides cover primitives, ADTs, tuples, functions, references/pointers, DSTs, closures, dynamic objects, opaque types, and several error/inference forms.
- Helper declarations `type_hasher`, `create_slice_type_record`, `create_str_type_record`, `create_dyn_obj_record`, and `get_implicit_enumeral_node_type` describe the internal layout toolkit.

## Control Flow
- The class is a `TyTy::TyConstVisitor`, so the implementation dispatches by semantic type kind rather than by syntax.
- `trait_object_mode` is stored as construction-time state, indicating some lowers depend on caller context rather than only on the source type.

## Dependencies
- Depends on `rust-compile-context.h` for `Context`, backend interning, and GCC tree integration.
- Requires the `TyTy` hierarchy through transitive includes.

## Integration Points
- Used across expression, statement, item, path, and coercion code whenever a backend type is required.
- The helper method declarations signal coupling with unsized types and enum representation logic elsewhere in the backend.

## Risks
- This header is broad: adding a new `TyTy` variant without a matching visitor override can cause compile or behavior gaps.
- The class owns context-sensitive lowering state (`trait_object_mode`), so callers must choose the right mode explicitly for trait-object-related code paths.

## Test/Build Signals
- Visitor signature drift against `TyTy::TyConstVisitor` is the main compile-time signal.
- Functional validation depends on the `.cc` implementation across many backend subsystems.
