# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-stmt.cc

## Purpose
This file lowers AST statements into HIR statements and acts as the adapter between expression/item lowerers and block-statement lists.

## Important APIs/Data Structures
`ASTLoweringStmt::translate` is the entry point. The implementation lowers `AST::ExprStmt`, `AST::LetStmt`, `AST::EmptyStmt`, and item-like statements by delegating to `ASTLoweringItem` or shared helpers such as `lower_extern_block` and `lower_macro_definition`. Resulting nodes include `HIR::ExprStmt`, `HIR::LetStmt`, `HIR::EmptyStmt`, and any HIR item node used in statement position.

## Control Flow
The visitor lowers one statement at a time, sets the `terminated` flag for expression statements via expression lowering, inserts location and statement mappings, and returns `nullptr` when the statement should not survive as HIR, such as a macro definition handled only for export bookkeeping. `LetStmt` lowering recursively lowers its pattern, optional type, initializer, and optional `else` expression.

## Dependencies
The file depends on the item, type, expression, and pattern lowerers plus `optional.h` for nullable statement components.

## Integration Points
Block lowering relies on this class to populate HIR statement lists. Because many Rust item forms are legal in statement position, this file is a central dispatcher to the item lowerer.

## Risks
Statement lowering mixes true statements with item nodes, so downstream consumers need to tolerate heterogeneous HIR statement contents. `LetStmt` also preserves optional `else` expressions, which depend on upstream AST support and later semantic passes understanding that shape.

## Test/Build Signals
Tests for expression statements, semicolon handling, `let-else`, item statements inside blocks, extern blocks in statement position, and macro definitions inside blocks are the main validation points.
