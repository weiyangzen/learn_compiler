# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-implitem.cc

## Purpose
This file lowers associated items that live inside impl blocks and trait definitions into their HIR counterparts.

## Important APIs/Data Structures
`ASTLowerImplItem::translate` and `ASTLowerTraitItem::translate` are the public entry points. Impl-item lowering handles type aliases, constants, and functions, building ordinary HIR item nodes and then registering them as impl items. Trait-item lowering handles functions, constants, and associated types, producing `HIR::TraitItemFunc`, `HIR::TraitItemConst`, and `HIR::TraitItemType`. The file uses where clauses, generic params, optional `SelfParam`, function parameter lists, and block-expression lowering.

## Control Flow
Both translators instantiate a visitor, lower the concrete associated item, then register location and def-id mappings. Function lowering recursively lowers generics, `self`, parameters, return types, where clauses, and optional bodies, then appends parameter/self mappings after the enclosing HIR function object exists. Trait-function lowering separates declaration data into `HIR::TraitFunctionDecl` and conditionally adds a body block.

## Dependencies
The file depends on general lowering helpers, type/expression/pattern/block lowerers, HIR item definitions, and AST item declarations.

## Integration Points
`ASTLoweringItem` delegates impl-block children to `ASTLowerImplItem`, and trait children to `ASTLowerTraitItem`. The output is later associated with parent trait or impl blocks through `Analysis::Mappings`.

## Risks
The code mixes ordinary HIR items with impl-item and trait-item wrapper registration, so mapping consistency matters. There is a comment noting that one trait-item self-param mapping path “looks fishy,” which signals some uncertainty in how early the self mapping should be inserted. Function lowering also assumes bodies exist for impl methods via `.value()` and would fail if upstream AST invariants change.

## Test/Build Signals
Associated type/const/function tests, default trait methods, impl methods with `self`, and mapping-sensitive diagnostics are the useful signals. Differences between trait declarations and impl definitions are particularly relevant here.
