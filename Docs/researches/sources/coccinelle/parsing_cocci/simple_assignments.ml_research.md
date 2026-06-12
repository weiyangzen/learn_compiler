# Research: sources/coccinelle/parsing_cocci/simple_assignments.ml

## Purpose
`simple_assignments.ml` marks assignment expressions in `Ast0` that are simple enough to also match declarations with initializers. It detects assignments whose left-hand side and operator are sufficiently unmodified and sets the AST flag used by later matching stages.

## Important APIs/data structures
- Module aliases for `Ast0_cocci`, `Ast_cocci`, `Visitor_ast0`, `Visitor_ast0_types`.
- Purity checks:
  `pure_mcodekind`, `semi_pure_mcodekind`.
- Shape predicates:
  `is_simple_assign`, `is_simple_ast_assign`.
- Diagnostic helper `warning`.
- `rebuild` rewrites `Ast0.Assignment(..., simple)` with an updated boolean.
- Recursive transformer `exp` descends into expressions, disjunctions, conjunctions, and optionals.
- Public pass `simple_assignments : Ast0_cocci.rule -> Ast0_cocci.rule`.

## Control flow
- For each expression statement, `simple_assignments` visits its expression tree via a rebuilder.
- When `exp` encounters `Ast0.Assignment`, it first checks whether the left-hand side is an identifier/meta-expression and the operator is a simple assignment.
- In sgrep mode it marks such assignments simple immediately.
- Otherwise, if the surrounding mcode is a minus replacement, it inspects the corresponding replacement AST to ensure the replacement assignment is still simple.
- In non-replacement cases it checks purity of the assignment wrapper, left side, and operator mcode kinds; only unchanged or minimally mixed contexts are accepted.
- Non-simple or transformed cases retain `false` and may emit debug warnings.

## Dependencies
- Uses AST modules and visitor infrastructure for rebuilding.
- Consults `Flag.sgrep_mode2`, `Flag_parsing_cocci.debug_parse_cocci`, and `Flag_parsing_cocci.show_iso_failures` for behavior and diagnostics.
- Compares against semantic AST constructors from `Ast_cocci` when inspecting replacement payloads.

## Integration points
- `parse_cocci.ml` runs this pass late in the minus-side `Ast0` normalization sequence, just before `Get_metas` and `Ast0toast`.
- Later matcher logic can use the `simple` flag on assignments to treat them as compatible with initialized declarations.

## Risks
- The logic is sensitive to exact `mcodekind` encodings and replacement payload structure; upstream changes in patch representation can break detection.
- The accepted left-hand side forms are intentionally narrow, so legitimate but more complex initializer-like assignments will not be marked simple.
- Warnings are conditional on debug flags, so silent false negatives are possible in normal runs.

## Test/build signals
- Focused tests should cover plain assignments, op-assignments, transformed operators/left sides, minus replacements, disjunctions, and sgrep mode.
- Because the pass rewrites an internal boolean flag, downstream matcher behavior is the strongest end-to-end validation signal.
