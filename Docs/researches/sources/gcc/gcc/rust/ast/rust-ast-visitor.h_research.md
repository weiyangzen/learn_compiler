# Research: sources/gcc/gcc/rust/ast/rust-ast-visitor.h

## Purpose
`rust-ast-visitor.h` declares the Rust AST visitor hierarchy: the pure abstract interface, the default recursive implementation contract, and a contextual variant that tracks nesting state. It is the core traversal API for the AST subsystem.

## Important APIs/data structures
`ASTVisitor` is the pure virtual base with `visit(...)` methods for the concrete AST node surface across attributes, paths, expressions, items, macros, patterns, statements, types, and builtin nodes. `DefaultASTVisitor` derives from it and declares concrete overrides plus helper methods:
- `visit_function_params(AST::Function&)`
- templated `visit(T&)` and `visit(std::unique_ptr<T>&)` adapters that call `accept_vis`
- shared visit helpers for substructures not covered directly by the pure interface, such as `GenericArgsBinding`, `PathExprSegment`, `QualifiedPathType`, `LoopLabel`, `MatchArm`, `Visibility`, `WhereClause`, `MacroInvocData`, `StructPatternElements`, and `MaybeNamedParam`
- attribute helpers `visit_outer_attrs` and `visit_inner_attrs`

`ContextualASTVisitor` adds `enum class Kind` and a `StackedContexts<Kind> ctx` member for nesting-aware traversals.

## Control flow
The interface is designed for double dispatch through `accept_vis`. Concrete nodes call back into the matching visitor overload, while `DefaultASTVisitor` supplies a standard recursive policy in the paired `.cc` file. The templated `visit` helpers let clients write uniform traversal code over values and `std::unique_ptr` children without manually dereferencing. `ContextualASTVisitor` narrows the control flow further by letting subclasses observe container context through the stack.

## Dependencies
Direct includes are `rust-ast-full-decls.h`, `rust-ast.h`, `rust-item.h`, `rust-path.h`, `rust-system.h`, and `rust-stacked-contexts.h`. This keeps the interface header lighter than including the full AST while still exposing all necessary types in method signatures.

## Integration points
Nearly every other file in this work item depends on this header directly or indirectly. `TokenCollector` implements its own visit surface outside the inheritance tree but still uses `accept_vis` conventions; `Dump` depends on `Visitable`; `PointerVisitor` subclasses `DefaultASTVisitor`; and general frontend analyses or rewrites are expected to implement or extend these visitor classes.

## Risks
The interface is intentionally exhaustive, which makes it stable for callers but expensive to maintain. Adding a new AST node usually requires edits in the forward-declaration header, this interface, the default implementation, and possibly pointer/dump collectors. The combination of pure virtual interface plus many helper overloads also means consumers must understand which methods are part of the strict override contract and which are convenience extensions on `DefaultASTVisitor`.

## Test/build signals
This header is a compile-time contract for the AST subsystem. If node declarations, `accept_vis` methods, or helper types drift, visitor implementations fail fast. The explicit separation between `ASTVisitor`, `DefaultASTVisitor`, and `ContextualASTVisitor` is also a strong design signal about the intended traversal layering.
