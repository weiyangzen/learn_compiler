# Research: sources/gcc/gcc/rust/resolve/rust-finalize-imports-2.0.h

## Purpose
This header declares `GlobbingVisitor`, the AST visitor used to finalize glob imports by copying visible names from a resolved container into the active name-resolution context.

## Important APIs/Data Structures
- `GlobbingVisitor(NameResolutionContext&)` constructor.
- `go(AST::GlobContainer*)` dispatcher.
- Container walkers for crates, modules, and enums.
- Item-level overrides for the item classes that can contribute globbed names.
- Stored `NameResolutionContext &ctx` reference.

## Control Flow
Callers provide an `AST::GlobContainer*`, then the visitor walks only the container contents relevant to glob import semantics and inserts names into the resolver state.

## Dependencies
The header depends on AST item/expression/container declarations, `NameResolutionContext`, `TopLevel` import metadata, and the `Early` pass header.

## Integration Points
The type is not a standalone compiler pass; it is a helper owned conceptually by early import resolution. It extends the namespace stacks rather than producing an external artifact.

## Risks
The header advertises only a narrow subset of AST overrides, so unsupported item categories are easy to miss. It also hard-codes a mutable resolver context dependency, which prevents pure analysis use.

## Test/Build Signals
This is declaration-only glue for a focused helper pass. Validation comes from the implementation and from import-resolution integration tests, not from any local checks.
