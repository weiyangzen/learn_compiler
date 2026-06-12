# Research: sources/gcc/gcc/rust/resolve/rust-late-name-resolver-2.0.h

## Purpose
This header declares `Resolver2_0::Late`, the pass that resolves ordinary names after early import and macro processing.

## Important APIs/Data Structures
- `Late(NameResolutionContext&)`, `go(AST::Crate&)`, and `new_label(...)`.
- Visitor overrides split between binding introduction and use resolution.
- Private helper `resolve_label(AST::Lifetime&)`.
- Pass-local booleans `funny_error` and `block_big_self`.

## Control Flow
Callers construct the pass with a shared `NameResolutionContext`, invoke `go(...)`, and let the visitor update binding stacks, labels, and final usage mappings as it walks the AST.

## Dependencies
The header depends on `rust-ast-full.h`, `rust-default-resolver.h`, and `rust-expr.h`.

## Integration Points
`Late` is the consumer of the scope tree and import/macro work created by the earlier passes. It is also the pass that prepares resolution data for type checking and diagnostics.

## Risks
The class surface is broad and tightly coupled to Rust-specific binding semantics. Because it overrides many fine-grained visitors, extending the AST can easily require touching this header and its implementation together.

## Test/Build Signals
This is declaration-only, but it defines the public shape of a core semantic pass. The implementation and end-to-end resolver tests provide the real coverage.
