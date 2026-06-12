# Research: sources/coccinelle/parsing_cocci/top_level.mli

## Purpose
`top_level.mli` publishes the AST0 pass that partitions parsed rule content into top-level declaration/code buckets and a cleanup pass that flattens temporary `TOPCODE` markers.

## Important APIs/data structures
- `val top_level : bool -> Ast0_cocci.rule -> Ast0_cocci.rule`
- `val clean : Ast0_cocci.rule -> Ast0_cocci.rule`
- The interface exposes exactly the two pipeline stages implemented by the module: classify and then normalize.

## Control flow
- Callers first choose whether ambiguous content must be forced into code with the boolean argument to `top_level`.
- `clean` can then erase temporary classification detail after consumers no longer need it.

## Dependencies
- Depends on the `Ast0_cocci.rule` type.

## Integration points
- Sits early in parsing/normalization before line computation and later semantic passes.
- The split API suggests some consumers need to observe `TOPCODE` before it is collapsed.

## Risks
- The interface hides the internal heuristic for variable declarations, so correct sequencing depends on external pipeline knowledge.

## Test/build signals
- Signature-level compatibility is the main build signal.
- Runtime validation comes indirectly from parser regression inputs that mix top-level code and declarations.
