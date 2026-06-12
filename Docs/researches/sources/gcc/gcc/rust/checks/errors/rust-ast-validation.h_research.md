# Research: sources/gcc/gcc/rust/checks/errors/rust-ast-validation.h

## Purpose
This header declares the AST validation visitor that performs syntax-context and semantic sanity checks before later compilation stages.

## Important APIs/Data Structures
- `ASTValidation` inherits `AST::ContextualASTVisitor`.
- Public entry point: `check(AST::Crate&)`.
- Overrides target modules, constants, lifetimes, loop labels, unions, functions, and traits.

## Control Flow
- The checker is designed for a full-crate walk with contextual state managed by the base visitor.

## Dependencies
- Includes full AST definitions and `rust-item.h`.

## Integration Points
- Sits earlier than HIR-based analyses and feature/privacy passes.

## Risks
- The narrow set of overrides means unsupported AST invariants must be validated elsewhere.

## Test/Build Signals
- Visitor API compatibility is the primary static signal; runtime validation is provided by AST semantic test cases.
