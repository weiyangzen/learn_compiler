# Research: sources/coccinelle/parsing_cocci/compute_lines.mli

## Purpose
This interface exposes the public line-computation contract for `Ast0_cocci` rule and statement trees. It isolates the rest of the parser pipeline from the implementation detail that line/attachment metadata is produced by a dedicated normalization pass.

## Important APIs/Data Structures
- `compute_lines : bool -> Ast0_cocci.rule -> Ast0_cocci.rule`
- `compute_statement_dots_lines : bool -> Ast0_cocci.statement Ast0_cocci.dots -> Ast0_cocci.statement Ast0_cocci.dots`
- `compute_statement_lines : bool -> Ast0_cocci.statement -> Ast0_cocci.statement`
- The leading `bool` parameter is the caller-controlled toggle that enables attachability inheritance used by later plus-code insertion logic.

## Control Flow
- The signature implies a pure transform from one AST shape to another, but the implementation performs an in-place flavored rebuild driven by recursive descent over `Ast0` nodes.
- The rule-level and statement-level entry points let callers compute metadata on partial trees without rebuilding full rules.

## Dependencies
- Depends only on `Ast0_cocci` types at the interface level.
- Consumers do not need the internals of `Ast_cocci`, token promotion, or attachment state to call these functions.

## Integration Points
- `context_neg.ml` uses the statement-dots entry point while stitching plus fragments.
- `function_prototypes.ml` uses the rule-level entry point before calling `Context_neg.context_neg`.
- Any downstream analysis that expects valid `Ast0.info.pos_info` and attachability flags should run after one of these functions.

## Risks
- The interface does not describe side conditions such as required prior AST cleanup or the meaning of the boolean flag, so misuse is easy without reading the implementation.
- Because only transformed ASTs are returned, callers may miss that metadata bugs will surface later in unrelated passes.

## Test/Build Signals
- Interface stability is compile-time enforced: renaming or reshaping these entry points will fail dependent modules immediately.
- Regression testing should focus on callers that compare or align minus/plus trees, because those consumers are most sensitive to line metadata correctness.
