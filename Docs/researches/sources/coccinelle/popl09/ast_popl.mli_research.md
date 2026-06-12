# Research: sources/coccinelle/popl09/ast_popl.mli

## Purpose
Publishes the `popl09` intermediate AST types for use by the rest of the pipeline.

## Important APIs/Data Structures
Exports the recursive variants `sequence`, `term`, `element`, `dots`, and `dots_bef_aft`, including `IfThen`, existential forms, and between-dots annotations.

## Control Flow
No executable flow is present. The interface fixes the shape of the richer POPL09 representation for all clients.

## Dependencies
Depends on `Ast_cocci` types.

## Integration Points
Compiles against every other file in `sources/coccinelle/popl09` that consumes the intermediate AST.

## Risks
Because all constructors are public, downstream modules are tightly coupled to any AST revision.

## Test/Build Signals
Interface stability is enforced by OCaml compilation. Runtime behavior is validated by translator and CTL conversion passes.
