# Research: sources/gcc/gcc/rust/checks/errors/rust-builtin-attribute-checker.h

## Purpose
This header declares the AST visitor responsible for validating builtin attributes and their placement on items.

## Important APIs/Data Structures
- Free function `check_valid_attribute_for_item(...)` exposes item-kind validation logic.
- `BuiltinAttributeChecker` inherits `AST::DefaultASTVisitor`.
- `default_outer_attribute_check(...)` is a templated helper that applies item checks and then recurses.
- Public entry points are constructor, `go(AST::Crate&)`, `visit(AST::Crate&)`, and `visit(AST::Attribute&)`, plus item-specific overrides.

## Control Flow
- The expected flow is full-crate traversal with specialized logic at crate, attribute, and item nodes.

## Dependencies
- Depends only on AST visitation declarations.

## Integration Points
- Paired with `rust-builtin-attribute-checker.cc` handlers and used alongside the more general `AttributeChecker`.

## Risks
- Only a subset of AST node kinds are visited explicitly because this checker focuses on item attributes.
- Correctness depends on `check_valid_attribute_for_item` and builtin-lookup tables staying synchronized.

## Test/Build Signals
- Build-time visitor compatibility and runtime attribute regression tests are the primary signals.
