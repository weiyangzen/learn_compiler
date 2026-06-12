# Research: sources/gcc/gcc/rust/ast/rust-ast-pointer-visitor.h

## Purpose
`rust-ast-pointer-visitor.h` declares the mutation-oriented visitor used when traversals may need to replace AST child pointers. It is the rewrite-capable counterpart to `DefaultASTVisitor`.

## Important APIs/data structures
The file defines `class PointerVisitor : public DefaultASTVisitor`. Its key API is the virtual `reseat(...)` family for owned pointer categories: `Expr`, `BlockExpr`, `Stmt`, `Item`, `AssociatedItem`, `ExternalItem`, `Type`, `TypeNoBounds`, and `Pattern`. By default these methods simply delegate back to `visit(ptr)`, but subclasses can override them to substitute new nodes. The header then declares a large set of overridden `visit(...)` methods covering the AST surface where pointer-aware traversal matters.

## Control flow
The class is designed around a simple rule: when a child is held in `std::unique_ptr` and may need replacement, call `reseat`; otherwise use ordinary `visit`. The header itself only declares the overrides, but the method list makes the intended traversal shape clear: it covers crate roots, most expression forms, function and impl items, patterns, statements, and many type nodes.

## Dependencies
Direct includes are `rust-ast-visitor.h`, `rust-ast.h`, and `rust-item.h`. Through inheritance and parameter types it depends on `DefaultASTVisitor`, the AST node hierarchy, and `std::unique_ptr` ownership APIs exposed by AST getters.

## Integration points
This header is the extension point for AST-rewriting passes. Any pass that needs to descend the Rust AST while preserving the option to replace subtrees can subclass `PointerVisitor`, override selected `reseat(...)` hooks, and rely on the existing visit coverage to reach children in a consistent order.

## Risks
The class surface is large and tightly coupled to concrete AST node classes, so every AST addition may require both new visit declarations and implementation support. Because default `reseat(...)` just visits the existing node, forgetting to override a reseat path in a transformation subclass can lead to a traversal that appears to work but never replaces nodes. The design also depends on AST ownership remaining `std::unique_ptr`-based.

## Test/build signals
The include guard and explicit override list provide compile-time signals of intended coverage. There are no local tests, but the virtual `reseat` boundary is a strong design signal that mutation use cases are first-class in the AST visitor stack.
