# Research: sources/coccinelle/parsing_c/danger.ml
## Purpose
Marks duplicated-token regions in multi-declarations and multi-field declarations as “dangerous” so later transformations know which shared tokens require special handling.

## Important APIs/data structures
- `add_danger` is the exported pass.
- Helper writers `danger_start`, `danger_end`, `danger`, and `nodanger` mutate `Ast_c.info.danger`.
- `undanger_type`, `undanger_onedecl`, and `undanger_fieldkind` selectively clear danger on per-declarator/per-field subparts after bulk marking.

## Control flow
- A visitor first marks all tokens inside targeted multi-declaration or multi-field regions as dangerous.
- The pass then walks each declarator/field component to clear danger from the pieces that are independently safe.
- Finally it computes min/max token positions for the enclosing declaration/field and tags explicit start/end markers.

## Dependencies
- Uses `Common`, `Ast_c`, `Visitor_c`, and `Lib_parsing_c`.
- Relies on declaration/field token extraction helpers and position ordering from sibling modules.

## Integration points
- Intended for transformation/unparsing logic that must avoid incorrect token deletion or duplication when AST nodes share token info.
- Closely tied to `Ast_c.info.danger` semantics.

## Risks
- The file comment explicitly assumes dangerous regions are not nested.
- Logic is specialized to multi-declarations and struct field declarations; new shared-token shapes elsewhere would be missed.
- Correctness depends on `ii_of_decl`/`ii_of_field` and positional min/max reflecting source order.

## Test/build signals
- The `.mli` exposes a single pass, so API stability is straightforward.
- Behavioral assurance depends on transformation scenarios involving comma-separated declarations and fields, where shared-token bugs would surface.
