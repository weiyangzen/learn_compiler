# Research: sources/coccinelle/parsing_c/danger.mli
## Purpose
Declares the token-danger annotation pass for parsed programs.

## Important APIs/data structures
- Exposes `add_danger : Ast_c.program -> unit`.
- The signature indicates an in-place mutation pass over the AST rather than a structural transform.

## Control flow
- No implementation here; contract is a side-effectful traversal over a whole program.

## Dependencies
- Depends on `Ast_c.program`.

## Integration points
- Fits into post-parse annotation pipelines before transformations or unparsing that inspect `Ast_c.info.danger`.

## Risks
- Mutation is implicit in the `unit` return type and can be overlooked by callers expecting pure passes.

## Test/build signals
- Very small compile-time surface.
- Runtime validation is indirect, through safer handling of shared tokens in transformation workflows.
