# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-item.cc

## Purpose
This file lowers top-level and module-level AST items into HIR items. It covers modules, type aliases, structs, enums, unions, statics, constants, functions, trait and impl blocks, extern blocks, macro definitions, and extern-crate items.

## Important APIs/Data Structures
`ASTLoweringItem::translate` is the main entry point. The implementation builds concrete HIR items such as `HIR::Module`, `HIR::TypeAlias`, `HIR::TupleStruct`, `HIR::StructStruct`, `HIR::Enum`, `HIR::Union`, `HIR::StaticItem`, `HIR::ConstantItem`, `HIR::Function`, `HIR::ImplBlock`, and `HIR::Trait`. `ASTLoweringSimplePath` separately lowers `AST::SimplePath` and `AST::SimplePathSegment` into HIR simple paths for places that need path-only lowering.

## Control Flow
`translate` visits the AST item, applies outer-attribute handling, and registers the resulting HIR item, location, and def-id mapping if lowering produced a node. Each visitor recursively lowers child types, generic params, where clauses, fields, variants, function parameters, bodies, or nested associated items. Impl and trait visitors allocate a parent mapping first, then lower children through `ASTLowerImplItem` or `ASTLowerTraitItem`, collect child hir-ids, build the enclosing block, and finally register parent-child mappings.

## Dependencies
The file depends on diagnostics plus the base, enum-item, type, impl-item, expr, pattern, and block lowerers, along with AST item declarations.

## Integration Points
This is the main bridge from fully expanded AST items into HIR. Statement lowering delegates item statements here, and `ExternCrate` lowering can recursively lower another crate’s AST via `ASTLowering::Resolve`, making this file part of cross-crate HIR construction as well.

## Risks
The file mixes structural lowering with several semantic checks: forbidden `self` in free functions, refutable parameter patterns, invalid defaulted type parameters in impl contexts, duplicate struct/union fields, and auto-trait registration. Some control flow still assumes bodies or definitions exist, and extern-crate lowering mutates `current_crate` in global mappings temporarily, which is delicate stateful behavior.

## Test/Build Signals
Top-level compile tests across all item kinds validate this file. Especially relevant are tests for free-function `self` rejection, impl generic defaults, enum item registration, auto traits, macro export visibility into mappings, and cross-crate lowering via `extern crate`.
