# Research: sources/coccinelle/tools/spgen/source/position_generator.ml

## Purpose
Chooses structurally appropriate locations to insert generated metapositions into `Ast0` nodes and returns rewritten AST fragments together with updated snapshot state.

## Important APIs/Data Structures
- Always-available helpers: `make_pos`, `mcode_pos`, `ident_pos`
- Optional generators: `expression_pos`, `declaration_pos`, `field_pos`, `statement_pos`
- Shared wrappers: `item_wrap`, `mcode_wrap`, `id_wrap`

## Control Flow
The module pattern-matches over many `Ast0` variants, preferring to place positions on identifiers or key mcodes, recursively descending into subexpressions when possible and returning `None` for unstarrable or ambiguous constructs such as dots and some disjunction cases.

## Dependencies
Uses `Ast0_cocci`, `Ast_cocci`, and `Snapshot`.

## Integration Points
Called from `rule_body.ml` and `disj_generator.ml` whenever `spgen` needs to mark a concrete source location for context/org/report generation.

## Risks
Coverage is broad but selective; unsupported mixed-disjunction type/case forms raise failures, and heuristics determine “best” positions rather than exact semantic anchors.

## Test/Build Signals
There are no direct tests here. Generated script correctness and parseability in regression runs are the main signals that inserted positions are valid.
