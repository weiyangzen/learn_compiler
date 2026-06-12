# Research: sources/coccinelle/parsing_cocci/insert_plus.mli

## Purpose
This interface exposes the single public operation that merges plus code into the minus/context AST.

## Important APIs/data structures
- `insert_plus : Ast0_cocci.rule -> Ast0_cocci.rule -> bool -> unit`
  - first rule argument: minus/context tree to mutate,
  - second rule argument: plus tree to read from,
  - boolean: true when no isomorphisms are active.

## Control flow
The signature implies an in-place merge step:
1. caller provides separate minus and plus trees,
2. merge mutates the first tree,
3. caller proceeds with the unified structure.

## Dependencies
- Publicly depends on `Ast0_cocci.rule`.

## Integration points
- This is a mandatory bridge between parsing of individual change layers and later AST-based analysis that expects combined token attachments.
- The boolean knob exposes a direct coupling to isomorphism-aware parsing behavior.

## Risks
- The `unit` return type hides substantial mutation, so callers must understand aliasing and not reuse stale assumptions about the minus tree.
- The boolean parameter is not self-documenting in the type; misuse could change attachment semantics.

## Test/build signals
- The narrow signature keeps compile-time coupling low while still making the mutation step explicit.
- Runtime correctness has to be established through parse/match integration because the interface carries no structured diagnostics.
