# Research: sources/gcc/gcc/rust/expand/rust-early-cfg-strip.h

## Purpose
Declares a targeted early cfg-stripping visitor for crate-level preprocessing.

## Important APIs/Data Structures
- `class EarlyCfgStrip : AST::DefaultASTVisitor`.
- `go(AST::Crate&)`: explicit pass entry point.
- `visit(AST::Crate&) override`: the only declared override.

## Control Flow
The header shows this pass as intentionally minimal: invoke `go`, which routes to a crate-only override, and otherwise rely on the inherited default visitor.

## Dependencies
- `rust-ast-visitor.h`.

## Integration Points
- Meant to be scheduled before the regular expansion visitor.
- Uses `DefaultASTVisitor::visit` through `using DefaultASTVisitor::visit`.

## Risks
- The file comment says “Some parts cannot be stripped during the expansion passes,” which signals hidden phase-order coupling.
- Because only `Crate` is overridden, expanding the pass’s scope later may require interface changes.

## Test/Build Signals
No local tests. Main signal is successful traversal over `AST::Crate` without disturbing other visitor behavior.
