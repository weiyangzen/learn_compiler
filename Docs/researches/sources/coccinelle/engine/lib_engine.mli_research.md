# Research: sources/coccinelle/engine/lib_engine.mli

## Purpose
This interface is the public contract for the engine’s core types. It exposes the predicate vocabulary, CTL aliases, binding extensions, and transformation payload types needed across the matching and rewriting pipeline.

## Important APIs/Data Structures
- Public type aliases: `mvar`, `ctlcocci`, `metavars_binding`, `metavars_binding2`.
- Public variants: `predicate`, `metavar_binding_kind2`, `labelval`.
- Public model types: `label_ctlcocci`, `quicklabel_ctlcocci`, `model`, `transformation_info`, `numbered_transformation_info`.
- Utility: `equal_binding : 'a list -> 'a list -> bool`.

## Control Flow
The interface is type-oriented, not algorithmic. It establishes the exact payload shapes exchanged between CFG labeling, rule matching, and transformation stages.

## Dependencies
It exposes types from `Ast_cocci`, `Ast_c`, `Wrapper_ctl`, `Ast_ctl`, and `Control_flow_c`, making it a cross-module boundary rather than a private helper.

## Integration Points
Any module that wants to interpret CTL predicates or consume transformation information should import this signature. It is the contract that lets printers and transformers operate without sharing implementation code.

## Risks
Because the interface is broad and central, even small variant changes have wide ripple effects. The generic `equal_binding` utility also exposes an order-insensitive semantic that downstream code may implicitly rely on.

## Test/Build Signals
Signature mismatches here will fail many engine builds immediately. Runtime coverage comes from whichever modules exercise predicate printing, CTL generation, and transformation processing.
