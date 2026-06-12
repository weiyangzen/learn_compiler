# Research: sources/coccinelle/parsing_cocci/strip_ast.ml

## Purpose
`strip_ast.ml` removes modification markers and line/location detail from `Ast_cocci` terms so structurally identical fragments can be compared without edit metadata noise. The comment calls out duplicate-term detection in disjunctions as the main use case.

## Important APIs/data structures
- The module builds a generic `strip` rebuilder from `Visitor_ast.rebuilder`.
- `mcode` recreates each mcode with `Ast.make_mcode (Ast.unwrap_mcode x)`, preserving raw token content while discarding attached metadata.
- It exports many specialized entry points such as `strip_ident`, `strip_expression`, `strip_typeC`, `strip_statement`, `strip_top_level`, and `strip_anything`.

## Control flow
- A single rebuilder is configured once and reused for every exported strip function.
- `donothing` reconstructs wrapped nodes from the recursively rebuilt payload, ensuring wrappers are recreated without original modification state.
- Each public function is just a projection of the common rebuilder onto one AST category.

## Dependencies
- Depends on `Ast_cocci` for constructors and mcode helpers.
- Uses `Visitor_ast.rebuilder` to get uniform traversal coverage across the AST.

## Integration points
- Likely used by passes that need structural equality or deduplication without caring about plus/minus/context annotations.
- Because it covers `anything`, the module can support generic comparison helpers outside one specific AST category.

## Risks
- The comment explicitly notes this is not semantically complete: nodes not treated specially may retain information, yielding false negatives in duplicate detection.
- The pass recreates terms aggressively, so code comparing physical identity rather than structural identity would break if mixed with stripped values.

## Test/build signals
- Interface and constructor drift in `Ast_cocci` or `Visitor_ast` will be caught at compile time.
- No direct tests are present; expected validation is through consumers such as duplicate detection in higher-level parser or optimizer paths.
