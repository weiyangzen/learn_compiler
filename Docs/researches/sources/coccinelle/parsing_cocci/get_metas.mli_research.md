# Research: sources/coccinelle/parsing_cocci/get_metas.mli

## Purpose
This interface exposes the normalization pass that converts implicit metavariable attachments into explicit `Ast0_cocci` structure.

## Important APIs/data structures
- `process : Ast0_cocci.rule -> Ast0_cocci.rule`: normalize a parsed rule.
- `process_anything : Ast0_cocci.anything -> Ast0_cocci.anything`: normalize an arbitrary fragment.

## Control flow
The interface suggests a two-entry workflow:
1. use `process` for ordinary full-rule parser output,
2. use `process_anything` for standalone fragments handled by other passes.

## Dependencies
- Depends only on `Ast0_cocci` in the signature.

## Integration points
- Later parser or transformation stages can stay agnostic to the implementation details of metavariable reattachment and just invoke one of the two exported functions.
- The presence of `process_anything` shows this pass is expected to operate outside whole-file parsing as well.

## Risks
- The interface does not advertise failure behavior, so callers must know from implementation or convention that malformed attachments can raise exceptions.
- No richer result type means success/failure is encoded via returned AST or exception only.

## Test/build signals
- The `.mli` guarantees callers only depend on the two normalization entrypoints.
- Compilation will catch accidental API expansion or signature drift between the implementation and consumers.
