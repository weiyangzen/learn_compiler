# Chunk Research: chunk_17859b3541f8_0001

Source: `sources/rust/src/tools/rust-analyzer/crates/hir/src/lib.rs`
Line range: 1-7256

## Scope Summary

This chunk covers almost the entire `hir` crate facade in rust-analyzer. It defines the high-level, IDE-facing HIR API over lower-level `hir_def`, `hir_expand`, `hir_ty`, `base_db`, and `syntax` internals. The file presents object-style wrapper types such as `Crate`, `Module`, `ModuleDef`, `Function`, `Type`, `Trait`, `Impl`, `Local`, `AssocItem`, and many related entities, then wires them to compiler-style query databases through `HirDatabase` and `DefDatabase`.

The chunk starts with module declarations, public re-exports, and imports, then defines public wrappers and conversion enums for crates, modules, definitions, fields, ADTs, function bodies, generics, impls, closures, types, callables, layout, scope definitions, visibility, crate ownership, containers, and name lookup. It ends at line 7256 inside the `impl_has_name_no_db!` macro definition, before that macro body is closed.

## Public API Surface

Primary facade modules and re-exports:

- Internal modules: `attrs`, `from_id`, `has_source`, `semantics`, `source_analyzer`, `display`.
- Public modules: `db`, `diagnostics`, `symbols`, `term_search`.
- Publicly re-exported API includes `HasAttrs`, `AttrsWithOwner`, `HasSource`, `Semantics`, `SemanticsScope`, diagnostics, CFG types, paths, name resolution structures, syntax/file position wrappers, macro expansion types, proc macro builders, MIR access, type display helpers, layout errors, language items, visibility, generic IDs, and selected `hir_ty` method-resolution types.
- Negative private imports intentionally prevent broad re-export of some internals, especially `Path` and span maps.

Core entity wrappers:

- `Crate` wraps `base_db::Crate`; exposes root module/file, dependencies, reverse dependencies, cfg options, edition, version/display name, doc root URL, importable dependency search, unstable feature checks, and a private `core` helper.
- `Module` wraps `ModuleId`; exposes name, crate, root/parent/children, path-to-root, visible scope entries, module path resolution, diagnostics, declarations, legacy macros, impls, path finding, doc keyword, and `#[path]` detection.
- `ModuleDef` is a namespace-level enum for `Module`, `Function`, `Adt`, `EnumVariant`, `Const`, `Static`, `Trait`, `TypeAlias`, `BuiltinType`, and `Macro`. It provides module/name/path/diagnostic/generic/body/attrs visibility dispatch.
- ADT wrappers include `Struct`, `Union`, `Enum`, `EnumVariant`, `Adt`, `Variant`, `Field`, tuple-field helpers, instantiated ADT/field variants, `StructKind`, and field-source AST bridging.
- Body wrappers include `AnonConst`, `InferBody`, `ExpressionStoreOwner`, and `DefWithBody`, with APIs for body type, debug HIR/MIR, expression/pattern/binding types, and diagnostics.
- Callable/value wrappers include `Function`, `Param`, `SelfParam`, `Const`, `Static`, `ExternCrateDecl`, `ExternBlock`, `Macro`, `Callable`, `CallableKind`, and internal `Callee`.
- Type and trait APIs include `Type`, `TypeNs`, `Trait`, `TraitRef`, `TraitPredicate`, `PredicatePolarity`, `BuiltinType`, `StaticLifetime`, `FnTrait`, `Impl`, `GenericDef`, `GenericSubstitution`, `GenericParam`, `TypeParam`, `LifetimeParam`, `ConstParam`, and `TypeOrConstParam`.
- IDE-facing scope and source wrappers include `Local`, `LocalSource`, `Label`, `DeriveHelper`, `BuiltinAttr`, `ToolModule`, `InlineAsmOperand`, `ScopeDef`, `Adjustment`, `Adjust`, `AutoBorrow`, and `OverloadedDeref`.
- Cross-cutting traits include `HasVisibility`, `HasCrate`, `HasContainer`, and the beginning of `HasName` plus the `impl_has_name!` macro invocation.

## Control Flow and Behavior

Diagnostics are the densest control-flow area:

- `Module::diagnostics` collects definition-map diagnostics for the current module, macro call diagnostics, recursive inline-module diagnostics, trait item diagnostics, ADT signature/field diagnostics, type alias diagnostics, legacy macro definition diagnostics, and impl diagnostics.
- Impl diagnostics perform coherence/orphan-rule checks, unsafe/safe trait implementation checks, negative impl checks, missing and redundant associated-item checks, specialization-aware missing-item suppression, type-lowering diagnostics, and recursive associated item diagnostics.
- `DefWithBody::diagnostics` collects nested block-module diagnostics, expression-store diagnostics, inference diagnostics, unsafe diagnostics, borrowck diagnostics, local mutability/unused-variable diagnostics, body validation diagnostics, type mismatch diagnostics, missing match arms, tail expression issues, and incorrect-case diagnostics.
- `macro_call_diagnostics`, `emit_macro_def_diagnostics`, `emit_def_diagnostic`, and `emit_def_diagnostic_` translate lower-level expansion/name-resolution diagnostics into public `AnyDiagnostic` variants with precise `InFile` ranges.

Name, visibility, and container control flow are mostly dispatch:

- Most wrapper methods map from public wrapper enums to lower-level IDs and query the database.
- `ModuleDef`, `AssocItem`, `ExternAssocItem`, `GenericDef`, `ScopeDef`, `HasCrate`, `HasContainer`, and `HasVisibility` use explicit match dispatch to preserve the facade boundary.
- Builtin derive impl methods are repeatedly special-cased because they do not always have normal `FunctionId`, `ImplId`, source, or generic-owner representations.

Type and method-resolution flow:

- `Type` stores a `ParamEnvAndCrate` plus `Ty`, so most operations preserve an environment while deriving related types.
- `Type::as_callable`, `Callable`, and `Param` convert function definitions, closures, coroutine closures, fn pointers, and `Fn*` trait implementors into a uniform callable shape.
- `Type::iterate_assoc_items_dyn`, `iterate_method_candidates_split_inherent`, and `iterate_path_candidates_split_inherent` use fast-reject simplified types, inherent impl indices, visible traits, and `MethodResolutionContext` probing to find items.
- `Type` exposes many predicate and projection helpers: reference/raw pointer inspection, array/tuple/ADT/builtin/dyn/impl-trait extraction, `IntoFuture`/`Future`/`Iterator` associated output normalization, trait implementation checks, copy/drop-glue checks, unification/coercion checks, autoderef, layout, and generic parameter walking.

Const/layout/evaluation flow:

- `Const`, `Static`, `AnonConst`, `EnumVariant`, and `Function` expose evaluation through const-eval or MIR interpretation queries.
- `EvaluatedConst` renders allocation data normally or through debug formatting; integer debug rendering manually reads bytes and adds hex output for values at least 10.
- `Layout` wraps `TyLayout` plus `TargetDataLayout` and exposes size, alignment, niches, field offsets, tuple offsets, tail padding, largest padding, and enum tag size.

## State and Data Ownership

Most public types are thin, copyable wrappers over interned IDs:

- `Crate`, `Module`, item wrappers, params, locals, labels, fields, and generic params are immutable handles. The actual state lives in query databases and lower-level arenas.
- `Type<'db>`, `TypeNs<'db>`, `TraitRef<'db>`, `TraitPredicate<'db>`, `Closure<'db>`, `ClosureCapture<'db>`, `Callable<'db>`, and `Layout<'db>` carry database-tied type data or references.
- `ExpressionStoreOwnerId`, `InferBodyId`, `DefWithBodyId`, `GenericDefId`, `AssocItemId`, `ItemContainerId`, and related lower-level IDs are used to bridge public API objects back to query-owned data.
- Source mapping state is accessed through `Body::with_source_map`, `ExpressionStore::with_source_map`, signature source maps, `ast_id_map`, and `HasSource`; this chunk does not own syntax trees directly.
- Scratch state is intentionally local, for example `impl_assoc_items_scratch` in `Module::diagnostics`, `FxHashSet` visited sets in `Type::walk`, and temporary vectors for scope/module/field APIs.

## Dependencies

Major lower-level dependencies:

- `hir_def`: definitions, IDs, lookup, item containers, signatures, expression stores, generic params, nameres diagnostics, module maps, visibility, lang items, layout representation, unstable features, and source mapping.
- `hir_ty`: inference, type lowering diagnostics, trait solving, method resolution, const eval, MIR interpretation, borrow checking, layout, dyn compatibility, closure analysis, built-in derives, autoderef, unification/coercion, and drop glue.
- `hir_expand`: macro IDs/kinds, macro call locations, expansion errors, proc macro kinds, macro file/range wrappers, names, paths, token trees, and attribute templates.
- `base_db`: crate identity, crate origin, crate metadata, dependency data, and all-crates traversal.
- `syntax` and `span`: AST nodes, pointers, syntax ranges, file IDs, editions, and source locations.
- Utility dependencies include `arrayvec` for fixed-small scope item collections, `either`, `itertools`, `rustc_hash::FxHashSet`, `triomphe::Arc`, `stdx`, and `rustc_type_ir`.

## Risks and Notable Edge Cases

- This file is a large facade boundary. Public re-exports intentionally leak some internals; comments warn that broad re-exporting can breach the intended compiler/IDE boundary.
- Builtin derive impl support is threaded through many APIs as exceptional control flow. Code frequently returns empty diagnostics, public visibility, synthetic containers, or special function signatures for these IDs.
- Several APIs contain FIXME/HACK notes: generic argument APIs do not fully handle const generics, some methods leak `TyKind::Param` via `instantiate_identity`, block module container handling is incomplete, some diagnostics are accidentally quadratic, GAT handling in `normalize_trait_assoc_type` is incomplete, and specialization-based missing associated item suppression may produce false negatives.
- `Type::contains_reference` defines a `_variant_id_to_fields` closure that computes field types but then uses a `variant_id_to_fields` closure returning `vec![]`; as visible in this chunk, ADT field traversal appears disabled or intentionally stubbed, so the method may only inspect generic args and direct references.
- `Function::eval` appends stderr using `output.stdout()` a second time instead of a distinct stderr accessor as visible in this chunk. This may be intentional if the output type aliases streams, but it looks suspicious from local context.
- Several code paths use `unwrap`, `expect`, `unreachable!`, or `never!` for assumed invariants: block modules must have parents, macro diagnostic ASTs must exist, local source patterns must be ident patterns, target data layout must be available for layout APIs, and associated item containers must be valid.
- Visibility and crate fallback for builtin types use `Crate::core(db).unwrap_or_else(|| all_crates(db)[0])`; an empty crate graph would panic, though typical callers likely always have at least one crate.
- Some APIs parse or touch syntax in high-level methods (`Local::is_param`, source mapping helpers), so they may be more expensive than pure ID queries.
- `ScopeDef::all_items` collapses `PerNs` into at most three entries and deduplicates identical type/value defs; callers that need raw namespace distinction need to use lower-level APIs.

## Unresolved Cross-Chunk References

- The requested line range ends at line 7256 inside `macro_rules! impl_has_name_no_db`, before the macro body, invocation, explicit `HasName for Param`, `ItemContainer`, `DocLinkDef`, method/path callback traits, path resolution helpers, parameter-environment helpers, `MacroCallIdExt`, and final re-exports visible after this chunk. This report therefore treats those later items as cross-chunk continuation, even though the same source file continues past the requested range.
- `container_id_to_hir` is referenced by `HasContainer` implementations in this chunk but is defined after line 7256.
- `push_ty_diagnostics`, `resolve_absolute_path`, `generic_args_from_tys`, `has_non_default_type_params`, and `param_env_from_*` helpers are referenced throughout this chunk but defined after the requested range.
- Macro-generated `HasName` implementations for no-db name types begin in this chunk but are not complete within the requested range.
- Many trait impls from `from_id`, `has_source`, `attrs`, and display modules are required for conversions and methods used here but are outside this file chunk.
