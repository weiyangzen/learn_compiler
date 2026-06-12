# Research: sources/gcc/gcc/rust/resolve/rust-identifier-path.cc

## Purpose
This file implements the small rewriting pass that converts selected `AST::IdentifierPattern` nodes into `AST::PathInExpression` nodes after early resolution has determined they should be interpreted as paths rather than bindings.

## Important APIs/Data Structures
- `IdentifierPathPass::IdentifierPathPass(...)`: stores the resolver context pointer and the set of node IDs to rewrite.
- `IdentifierPathPass::go(...)`: crate-level driver.
- `IdentifierPathPass::reseat(std::unique_ptr<AST::Pattern>&)`: pointer visitor hook that performs the replacement.

## Control Flow
The pass traverses the crate with `AST::PointerVisitor`. When `reseat(...)` sees a pattern pointer whose node kind is `Identifier` and whose node ID is in `ident_path_to_convert`, it builds a single-segment `AST::PathInExpression` and replaces the original pattern node in-place.

## Dependencies
It depends on `rust-identifier-path.h`, `rust-pattern.h`, and general system/AST support.

## Integration Points
`Early::go(...)` invokes this pass after macro and import processing. The rewriting step feeds directly into later resolution and pattern semantics by changing the AST shape before `Late` runs.

## Risks
The replacement constructs the new path with empty attributes and only a single segment, so any metadata carried only on the original identifier pattern could be lost. The stored `ctx` pointer is currently unused in the implementation, which suggests either future expansion or leftover API surface.

## Test/Build Signals
The file is small and deterministic, with no local assertions beyond type-based casting assumptions. Behavior is likely covered only indirectly by pattern-disambiguation parser/resolver tests.
