# Research: sources/coccinelle/parsing_cocci/unify_ast.mli

## Purpose
`unify_ast.mli` defines the public compatibility/unification API for parsed `Ast_cocci` patterns and AST0-derived types.

## Important APIs/data structures
- `type res = NO | MAYBE`
- `val unify_statement_dots : Ast_cocci.statement Ast_cocci.dots -> Ast_cocci.statement Ast_cocci.dots -> res`
- `val fullType_compatible : Ast_cocci.fullType -> Ast_cocci.fullType -> bool`
- `val typeC0_compatible : Ast0_cocci.typeC -> Ast0_cocci.typeC -> bool`
- The comments on the type-compatibility functions clarify they compare structure modulo unknown parts.

## Control flow
- The interface splits statement-pattern overlap from type compatibility, implying different consumers in the pipeline.
- `NO`/`MAYBE` exposes the implementation's conservative philosophy rather than pretending to compute exact satisfiability.

## Dependencies
- Depends on both `Ast_cocci` and `Ast0_cocci` types.

## Integration points
- Usable anywhere later analyses need to ask whether two statement-dot patterns or two types are structurally compatible.

## Risks
- The two-valued `NO`/`MAYBE` API can encourage over-acceptance if callers interpret `MAYBE` as likely rather than merely possible.

## Test/build signals
- Changes in AST statement-dots or type representations will surface here immediately at compile time.
