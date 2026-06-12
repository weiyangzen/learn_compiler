# Research: sources/gcc/gcc/rust/resolve/rust-identifier-path.h

## Purpose
This header declares `IdentifierPathPass`, the AST pointer-rewriting pass used to convert certain identifier patterns into path expressions after early name-resolution disambiguation.

## Important APIs/Data Structures
- `IdentifierPathPass(NameResolutionContext&, std::set<NodeId>)` constructor.
- Static `go(AST::Crate&, NameResolutionContext&, std::set<NodeId>)` convenience entry point.
- `reseat(std::unique_ptr<AST::Pattern>&)` override from `AST::PointerVisitor`.
- Stored members: resolver-context pointer and the `ident_path_to_convert` set.

## Control Flow
Callers hand the pass a precomputed set of ambiguous pattern node IDs. The visitor then walks the crate and rewrites only those matching pattern nodes through the `reseat(...)` hook.

## Dependencies
The header depends on the AST pointer-visitor framework and the new resolver context declarations.

## Integration Points
This pass is tightly coupled to `Early`, which decides which identifiers must be reinterpreted before `Late` resolves the rest of the crate.

## Risks
Because the pass mutates pointer ownership in-place, any later code assuming stable pattern node identity must tolerate replacement. The presence of `NameResolutionContext` in the constructor also couples the pass to resolver internals even though the current implementation barely uses it.

## Test/Build Signals
This is a declaration-only helper. The lack of local invariants means validation comes from the small implementation and from end-to-end pattern disambiguation tests.
