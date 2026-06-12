# Research: sources/gcc/gcc/rust/backend/rust-compile-type.cc

## Purpose
Converts `TyTy` semantic types into GCC backend types. This file is the backend’s central Rust-type layout engine, covering primitives, references, tuples, arrays, slices, closures, function signatures, ADTs, dynamic objects, and several error/inference forms.

## Important APIs/Data Structures
- `TyTyResolveCompile::compile(ctx, ty, trait_object_mode)` is the canonical entry point.
- `TyTyResolveCompile` is a `TyTy::TyConstVisitor` with per-type `visit(...)` overloads.
- `get_unit_type`, `get_implicit_enumeral_node_type`, `create_slice_type_record`, `create_str_type_record`, and `create_dyn_obj_record` are key layout helpers.
- Uses GCC `tree` records/unions/arrays/function types and backend flags such as `RS_DST_FLAG`, `RS_CLOSURE_FLAG`, `TYPE_MAIN_VARIANT`, `TYPE_PACKED`, and `TYPE_USER_ALIGN`.

## Control Flow
- `compile` destructures aliases/wrappers, visits the semantic type, and interns named types through `ctx->insert_compiled_type` when possible.
- Primitive visits map directly to backend integer/float/bool/char types; unsupported inference/const-param/projection/placeholder cases usually return `error_mark_node`.
- ADT lowering branches between non-enum records/unions and enum lowering. Enums are emitted as a struct containing a discriminant plus a payload union of per-variant records.
- Tuple lowering uses Rust/GDB-compatible field names `__0`, `__1`, ... and treats zero-field tuples as the shared unit type.
- Reference and pointer lowering special-case DST forms (`[T]`, `str`, dyn traits) by emitting fat-pointer-like records; otherwise they wrap the compiled base type with mutability-aware qualifiers.
- Closure lowering builds a capture record of references to captured locals and marks the record with `RS_CLOSURE_FLAG`.
- Dynamic object lowering either returns a pointer-sized integer in `trait_object_mode` or emits a `{pointer, vtable[]}` DST record.

## Dependencies
- Depends on `rust-compile-context.h` and `Context` caches for type interning and builtin lookups.
- Uses `fold-const.h`, `stor-layout.h`, and GCC tree helpers for layout, constant folding, and array domains.
- Reads `TyTy` metadata extensively, including repr options, substitution strings, object items, capture node ids, and constant array capacities.
- Uses backend factories for named types, record types, union types, function types, pointer/reference types, and integer sizing.

## Integration Points
- Every major backend lowering phase depends on this file when it needs a GCC type for an expression, local variable, function signature, enum constructor, or DST coercion.
- Pattern lowering and path constructor resolution assume the enum layout shape produced here.
- `HIRCompileBase::coercion_site`, dynamic trait-object coercions, and proc-macro metadata emission all consume types built here.

## Risks
- Enum layout is explicitly nontrivial and documented inline; any change must stay synchronized with pattern matching, constructor code, and debugger expectations.
- Many type kinds still return `error_mark_node`, so unsupported or incompletely normalized types can fail late in backend lowering.
- `get_unit_type` caches a single global unit type chosen using the current crate’s first item locus; that is convenient but not obviously thread-safe or multi-context-safe.
- DST records rely on backend-specific flags and `TYPE_MAIN_VARIANT`, so incorrect flagging can break unsized coercions and slice/trait-object access.
- Array capacities must be compile-time const values; otherwise lowering emits an error and abandons the type.

## Test/Build Signals
- High-value tests include repr-packed/align structs, tuple naming, enums with unit/tuple/struct variants, array capacities, slices/str/dyn trait references, closures, and C-ABI unit-return functions.
- Breakage often appears as wrong field offsets, failed pattern matches, bad coercions, debugger-visible layout regressions, or GCC middle-end layout assertions.
- The file calls `layout_type` explicitly in several places, which makes backend layout regressions easier to catch during compilation.
