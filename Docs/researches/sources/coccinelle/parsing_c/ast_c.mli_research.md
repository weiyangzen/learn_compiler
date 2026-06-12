# Research: sources/coccinelle/parsing_c/ast_c.mli
## Purpose
Publishes the parsing-layer AST contract for Coccinelle’s C/C++ front end, exposing both the recursive syntax tree and the helper API needed by annotation, CFG, CPP, matching, and unparsing passes.

## Important APIs/data structures
- Exposes core recursive syntax types for names, types, expressions, statements, declarations, definitions, CPP directives, includes, `ifdef` guards, templates, and programs.
- Exposes token metadata via `parse_info`, `info`, `danger`, comment structures, and wrapper aliases.
- Exports helper values/functions such as `emptyComments`, `fakeBeforeInfo`, `fakeAfterInfo`, `unwrap_*`, `mk_*`, source-position accessors, annotation accessors, comment accessors, and stringification helpers.

## Control flow
- No runtime control flow is implemented here; the file defines interfaces only.
- The interface nonetheless encodes expected mutation points through refs in `info`, expression typing state, and include-relative-position fields.

## Dependencies
- Publicly depends on types from `Common`, `Ast_cocci`, `Token_annot`, and `Token_c`.
- The exposed API assumes consumers understand parser-side conventions like fake tokens, expanded tokens, and structured `ifdef` guards.

## Integration points
- Every listed sibling implementation module imports some portion of this interface.
- The breadth of exported constructors makes this file the stability boundary for CFG building, macro/include processing, comparisons, comment annotation, and token-danger marking.

## Risks
- Because almost the entire AST is public, representation changes are high-cost and ripple broadly.
- Mutable refs are part of the interface, so callers can create action-at-a-distance bugs without violating types.

## Test/build signals
- The main signal is compile-time compatibility: any mismatch with `ast_c.ml` or downstream exhaustive matches breaks builds quickly.
- Lack of behavioral code means verification is mostly exercised transitively through parser, CFG, and transformation workflows.
