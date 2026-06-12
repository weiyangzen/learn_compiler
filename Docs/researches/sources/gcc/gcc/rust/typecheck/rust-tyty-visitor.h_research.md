# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-visitor.h

## Purpose
Defines the mutable and const visitor interfaces for the full `TyTy` type hierarchy, enabling operations like call checking and variance analysis to dispatch without repeated `switch` logic.

## Important APIs/Data Structures
- `TyVisitor`: pure virtual `visit(...)` interface over mutable `TyTy` nodes.
- `TyConstVisitor`: const parallel interface for read-only traversals.
- Covered node kinds include inference, ADTs, tuples, functions, pointers/references, generics, const generics, placeholders, projections, dynamic objects, closures, and opaque types.

## Control Flow
- Concrete `TyTy` classes call back into these interfaces via `accept_vis`.
- Visitors selectively implement behavior per kind; unhandled kinds are usually rejected in the concrete visitor implementation, not here.

## Dependencies
- Includes `rust-tyty.h` for complete type declarations.

## Integration Points
- `TypeCheckCallExpr` subclasses `TyVisitor`.
- Variance analysis defines template visitors on top of `TyVisitor`.
- Any new `TyTy` node requires synchronized updates here and in every visitor implementation.

## Risks
- This interface is a central maintenance point: missing a new type kind causes compile breaks or latent `rust_unreachable()` paths.
- The visitor list is long and hand-maintained, so mismatch between `TyVisitor` and `TyConstVisitor` would be easy to introduce.

## Test/Build Signals
- Build failures are the main guard because new `TyTy` classes must satisfy both interfaces.
- Runtime correctness is exercised indirectly by all passes that call `accept_vis`.
