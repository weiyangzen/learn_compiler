# Research: sources/gcc/gcc/rust/checks/errors/rust-attribute-checker.h

## Purpose
This header declares the broad AST visitor used for pre-expansion attribute validation.

## Important APIs/Data Structures
- `AttributeChecker` inherits `AST::DefaultASTVisitor`.
- Public API: constructor and `go(AST::Crate&)`.
- Private helper `check_inner_attribute(...)` is declared but the visible implementation centers on concrete visitor overrides instead.
- The class overrides a very large cross-section of AST node types to allow targeted attribute checks anywhere they may appear.

## Control Flow
- Traversal is full-AST, but most node handlers are expected to be no-ops unless a context-specific attribute rule applies.

## Dependencies
- Depends only on `rust-ast-visitor.h` at declaration time.

## Integration Points
- Runs before later semantic phases that assume attributes are contextually well formed.
- Works alongside `BuiltinAttributeChecker`.

## Risks
- The large override matrix creates maintenance burden and can drift from the actual set of checks implemented in the `.cc`.
- Mismatch between declared intent and stub-heavy implementation can leave gaps.

## Test/Build Signals
- Compile-time visitor compatibility is substantial because the class names almost every AST node family.
- Runtime validation depends on focused attribute regression tests.
