# Research: sources/coccinelle/parsing_cocci/single_statement.mli

## Purpose
`single_statement.mli` exposes the preprocessing pass that rewrites parsed SmPL rules to handle unsafe single-statement branch contexts around dots.

## Important APIs/data structures
- `val single_statement : Ast0_cocci.rule -> Ast0_cocci.rule`
- The interface is deliberately narrow: callers only see a whole-rule transformer over `Ast0_cocci.rule`.

## Control flow
- The interface implies whole-rule invocation rather than piecemeal mutation of statements or top-level fragments.
- Since there is only one exported function, sequencing is controlled by the caller in the broader parsing pipeline.

## Dependencies
- Depends on the `Ast0_cocci.rule` type.
- Implicitly couples to the implementation's use of AST0 metadata and line recomputation, even though those details are hidden here.

## Integration points
- Upstream code can insert this pass after parsing into `Ast0_cocci.rule` and before later normalization, type inference, or matching logic.
- The lack of additional helpers keeps the module interchangeable as a single pipeline stage.

## Risks
- The minimal interface hides the fact that the pass is conservative and branch-sensitive; callers need to know from pipeline conventions when it is safe to run.
- Any future need for configuration would require an interface change because no parameters beyond the rule are exposed.

## Test/build signals
- Build-time signal is straightforward: any AST0 type change that invalidates the pass signature will surface here.
- Behavioral validation is indirect through parser/regression runs that execute the full preprocessing chain.
