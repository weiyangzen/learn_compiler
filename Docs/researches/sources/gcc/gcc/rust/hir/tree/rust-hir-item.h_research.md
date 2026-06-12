# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-item.h

## Purpose
`rust-hir-item.h` declares the Rust HIR nodes for item-level constructs: modules, imports, functions, type aliases, structs, enums, unions, constants, statics, traits, impls, and extern blocks, along with supporting generic/where-clause/function-parameter structures. It is the core interface for top-level and module-level HIR.

## Important APIs/Data Structures
`Item` is the abstract base for all item nodes, extending `Stmt` and `WithOuterAttrs`. It introduces the `ItemKind` discriminator, cloning through `clone_item`, stringification, and the `get_hir_kind` override that marks these nodes as `Node::ITEM`. `VisItem` layers visibility on top of `Item`. `TypeParam`, `WhereClauseItem`, `WhereClause`, `SelfParam`, `FunctionQualifiers`, and `FunctionParam` provide the reusable metadata used across many concrete items.

The file then declares a wide item family: module/import forms (`Module`, `ExternCrate`, `UseTree*`, `UseDeclaration`), callable/type forms (`Function`, `TypeAlias`), algebraic data types (`Struct`, `StructStruct`, `TupleStruct`, `Enum`, `EnumItem*`, `Union`), value items (`ConstantItem`, `StaticItem`), trait/impl nodes (`TraitFunctionDecl`, `TraitItem*`, `Trait`, `ImplBlock`), and FFI nodes (`ExternalItem`, `ExternalStaticItem`, `ExternalFunctionItem`, `ExternalTypeItem`, `ExternBlock`). Most of these offer clone hooks, visitor entry points, location access, name access, and ownership of child HIR nodes via `unique_ptr` or vectors.

## Control Flow
The header encodes polymorphic control flow rather than algorithms. Consumers first branch by `ItemKind` or by C++ dynamic type, then traverse children through visitor dispatch or explicit getters. Ownership flow is a major design feature: nearly every node exposes a deep-clone path to duplicate nested generic parameters, fields, types, expressions, or subitems safely. The presence of `WithInnerAttrs` and `WithOuterAttrs` in multiple classes shows that attribute propagation is part of the item-level control model.

Some helper types also encode semantic decisions. `SelfParam` distinguishes the Rust implicit self forms, `FunctionQualifiers` records `async`/`const`/`unsafe`/`extern` state, and `WhereClauseItem` abstracts over lifetime and type-bound constraints.

## Dependencies
The file includes `optional.h`, `rust-abi.h`, `rust-hir-stmt.h`, `rust-common.h`, `rust-hir-visibility.h`, `rust-hir-generic-param.h`, and `rust-system.h`. That dependency profile shows it is a high-level aggregator over lower HIR abstractions, Rust ABI definitions, attribute handling, and utility types.

## Integration Points
`rust-hir-item.h` is one of the central integration surfaces for the Rust frontend. It depends on statement, type, pattern, expression, bound, trait, and visibility subsystems, and in turn supplies the item nodes that whole-crate HIR traversals operate on. The forward declarations seen elsewhere and the implementation in `rust-hir-item.cc` both pivot around this header. Its `Node::BaseKind` integration also ties item nodes back to generic HIR downcasting and visitor frameworks.

## Risks
The file is large and mixes abstract interfaces with many concrete declarations, making it easy for invariants to drift. It relies heavily on mutable accessors and manual deep-copy conventions, so correctness depends on implementation discipline in the corresponding `.cc` file. Several APIs assume required pointers are non-null and enforce that only through `rust_assert`, which is weaker than making invalid states unrepresentable.

Because so many item families share helper types such as `GenericParam`, `WhereClause`, and `Visibility`, a subtle contract change in one helper can affect a wide swath of HIR nodes.

## Test/Build Signals
This is a foundational declaration header with no direct tests. Its build significance is high because it defines most top-level Rust HIR node types. The include guard, clone contracts, and visitor-facing API strongly suggest it is compiled transitively throughout the Rust frontend and validated mainly through broad compiler builds rather than file-local tests.
