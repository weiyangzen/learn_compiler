# Research: sources/gcc/gcc/rust/checks/errors/rust-ast-validation.cc

## Purpose
This file performs early semantic validation directly on the AST, catching illegal combinations and malformed constructs before deeper analysis.

## Important APIs/Data Structures
- `ASTValidation` extends `ContextualASTVisitor`, so it can inspect syntactic context such as whether traversal is inside a trait or impl.
- Custom checks cover lifetimes, loop labels, associated constants, unions, functions, traits, and modules.

## Control Flow
- `visit(AST::Lifetime&)` rejects keyword lifetimes other than `static` and `_`.
- `visit(AST::LoopLabel&)` rejects labels built from keywords and deliberately avoids descending into the embedded lifetime object.
- `visit(AST::ConstantItem&)` checks for missing bodies outside traits.
- `visit(AST::Union&)` rejects empty unions.
- `visit(AST::Function&)` enforces combinations around `default`, `async`, `const`, `self`, foreign functions, variadics, and required bodies.
- `visit(AST::Trait&)` enforces auto-trait restrictions on generics, supertraits, and items.
- `visit(AST::Module&)` rejects `unsafe mod`.

## Dependencies
- Uses AST contextual visitation, keyword tables, diagnostics, and item-kind context tracking.

## Integration Points
- Intended to run early in semantic checking, before HIR lowering or later analysis assumes these invariants.

## Risks
- Rule coverage is selective; only a subset of Rust's AST invariants is checked here.
- Some diagnostics are tied closely to current language policy and may need updates as Rust semantics evolve.

## Test/Build Signals
- Emits specific Rust error codes like `E0130`, `E0379`, `E0567`, `E0568`, `E0380`, and `E0706`.
- AST validation regression tests are the expected verification mechanism.
