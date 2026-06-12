# Research: sources/gcc/gcc/rust/ast/rust-item.h

## Purpose
`rust-item.h` is the main declaration hub for Rust frontend AST item nodes in GCC. It defines generic parameters, where-clause nodes, function parameters, module/import nodes, major item kinds such as functions, structs, enums, traits, impls, constants, statics, and extern block members. The file establishes the ownership and visitor contracts that later parser, expansion, name resolution, and lowering passes consume.

## Important APIs/data structures
- `TypeParam`, `ConstGenericParam`, `WhereClause`, `LifetimeWhereClauseItem`, and `TypeBoundWhereClauseItem` model generic signatures and constraints. Most constructors allocate fresh `NodeId`s through `Analysis::Mappings::get ().get_next_node_id ()`.
- `Param` is the abstract base for `SelfParam`, `FunctionParam`, and `VariadicParam`; each exposes clone and visitor hooks plus typed accessors guarded by `rust_assert`.
- `Module`, `ExternCrate`, `UseTree*`, and `UseDeclaration` represent namespace-level loading and import structure. `Module` distinguishes `LOADED` versus `UNLOADED` modules and declares `process_file_path()` and `load_items()` for deferred external module loading.
- `FunctionQualifiers` carries `default`, `async`, `const`, `unsafe`, and `extern ABI` flags independently from `Function`.
- Core item families are split by semantic role: `Function`, `TypeAlias`, `Struct`/`StructStruct`/`TupleStruct`, `Enum` and `EnumItem*`, `Union`, `ConstantItem`, `StaticItem`, `TraitItemType`, `Trait`, `Impl`, `InherentImpl`, `TraitImpl`, `ExternalTypeItem`, `ExternalStaticItem`, and `ExternBlock`.
- Many item types also implement mixin-style interfaces such as `AssociatedItem`, `ExternalItem`, and `GlobContainer`, which is how the same AST node participates in traits, impls, extern blocks, or glob export traversal.

## Control flow
- Construction is almost entirely value-centric: parser-created nodes move in owned vectors of `unique_ptr`, and copy/assignment paths deep-clone children with `clone_*` methods.
- `accept_vis(ASTVisitor&)` is declared on all visitable item and sub-item nodes; later passes dispatch through these visitor entry points rather than type-switching manually.
- “Strip” behavior is encoded per node through `mark_for_strip()` and `is_marked_for_strip()`. Most implementations invalidate a required field such as a name, body, type, or tree pointer instead of tracking a separate state object.
- Module loading is the only explicitly deferred control path in this header: an `UNLOADED` `Module` retains filenames/scope metadata until expansion or another loader pass materializes its items.
- Trait and impl nodes preserve separate vectors for generic params, bounds, where-clauses, inner attrs, and associated items, so downstream passes can walk signatures before bodies.

## Dependencies
- Includes pull in the AST base layer (`rust-ast.h`), node-id mapping support (`rust-hir-map.h`, `rust-mapping-common.h`), path and expression definitions (`rust-path.h`, `rust-expr.h`), and common utilities (`rust-common.h`).
- The header relies heavily on polymorphic base types defined elsewhere: `Item`, `VisItem`, `Pattern`, `Type`, `Expr`, `BlockExpr`, `AssociatedItem`, `TraitItem`, `ExternalItem`, `Visibility`, `Attribute`, and `TypeParamBound`.
- `tl::optional` is used where syntax is truly optional (`function_body`, `else_expr`, optional lifetime/default values) instead of sentinel pointers alone.

## Integration points
- Parser output lands directly in these node types; most constructors are parser-facing and accept already-parsed children.
- Macro expansion and stripping logic interact with `mark_for_strip()` conventions, especially for items that can be conditionally removed.
- Name resolution and HIR mapping depend on stable `NodeId`s, item names, path-bearing imports, and the `GlobContainer` interface on `Module` and `Enum`.
- Trait checking and impl processing depend on `AssociatedItem` cloning and on the preserved distinction between inherent and trait impls.
- ABI and FFI handling uses `FunctionQualifiers`, `ExternalTypeItem`, `ExternalStaticItem`, and `ExternBlock`.

## Risks
- Many copy-assignment operators reserve and append cloned children without clearing the destination vectors first; repeated assignment can accumulate duplicates unless callers only assign into fresh objects.
- `mark_for_strip()` uses per-class invalidation tricks rather than a uniform flag, so downstream code must respect each node’s invariant or it can dereference null/empty fields.
- Several comments call mutable getters “dodgy”; many APIs expose internal vectors and pointers directly, so later passes can violate invariants accidentally.
- `Function` inherits both `VisItem` and `ExternalItem` and aliases node identity through `Stmt::node_id`; that coupling is subtle and easy to misuse when changing base classes.
- `EnumItemDiscriminant` is annotated as outdated relative to stabilized Rust syntax, so this file intentionally carries technical debt around enum discriminants.

## Test/build signals
- There are no tests or executable logic in this header, but the density of deep-copy code means compile coverage and AST cloning tests are important.
- `rust_assert` guards indicate expected invariants that debug builds should catch quickly if parser or expander code constructs invalid nodes.
- The presence of deferred module loading, trait/impl cloning, and strip markers suggests good regression targets are parser round-trips, conditional-compilation stripping, and repeated clone/assignment behavior.
