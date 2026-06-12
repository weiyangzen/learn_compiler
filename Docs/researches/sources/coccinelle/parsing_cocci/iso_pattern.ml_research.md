# Research: sources/coccinelle/parsing_cocci/iso_pattern.ml

## Purpose
This is the core isomorphism engine for SmPL parser ASTs. It matches isomorphism alternatives against `Ast0_cocci` nodes, binds metavariables and hidden position variables, instantiates alternate forms, merges plus/minus context correctly, and rewrites rules to include equivalent disjunctive variants.

## Important APIs/data structures
- `type isomorphism = Ast_cocci.metavar list * Ast0_cocci.anything list list * string`: metavariable declarations, grouped alternatives, and iso name.
- `type reason = NotPure | NotPureLength | ContextRequired | NonMatch | Braces | Nest | Position | TypeMatch`: explains failed checked matches.
- `'a either = OK of 'a | Fail of reason`: local success/failure carrier for matchers.
- `anything_equal`, `add_binding`, `add_dot_binding`, `add_multi_dot_binding`: binding and equality helpers.
- `match_maker`: generates the family of checked matchers for expressions, declarations, statements, types, and statement dots.
- `make_minus`: converts instantiated context code into minus code when the matched model requires it.
- `rebuild_mcode`: deep-copies mutable mcode cells before instantiating alternatives.
- `instantiate`: substitutes bound metavariables and hidden position variables into a model alternative.
- `mkdisj`, `transform_expr`, `transform_type`, `transform_decl`, `transform_stmt`, `transform_top`, `transform`: rewrite matching nodes into disjunctions of isomorphic forms.
- `apply_isos`: public top-level pass over a parsed rule.

## Control flow
1. `apply_isos` first `rewrap`s each isomorphism alternative into context-wrapped `Ast0` form and records the current rule name.
2. For each top-level rule element and each isomorphism, `transform` runs a combiner/rebuilder that attempts expression, type, declaration, statement, and top-level rewrites under an iso limit.
3. Each `transform_*` function prepares alternatives with dot counts and delegates to `mkdisj`.
4. `mkdisj` tries alternatives in order:
   - runs a strict matcher from `match_maker`,
   - optionally emits detailed failure warnings when relaxed matching succeeds but strict checks fail,
   - if one alternative matches, creates fresh metavariables for undeclared iso-introduced names,
   - instantiates every alternative under the discovered bindings,
   - copies plus/minus context from the matched model,
   - wraps the results into a disjunction and marks the original match as minus/context as required.
5. `instantiate` rebuilds AST nodes, resolves bindings, propagates hidden position variables, and copies mutable mcode cells with `rebuild_mcode`.
6. After all rewrites, `Compute_lines.compute_lines true` recomputes location metadata for the transformed rule.

## Dependencies
- Core AST/traversal dependencies: `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, `Visitor_ast0_types`.
- Output/diagnostic helpers: `Unparse_ast0`, `Dumper`, `Common`.
- Type compatibility: `Unify_ast.typeC0_compatible`.
- Global runtime flags: `Flag`, `Flag_parsing_cocci`.
- Line recomputation: `Compute_lines`.
- This file also interoperates with hidden-position tags produced by `iso_compile`.

## Integration points
- Consumes parsed isomorphism declarations and rewrites ordinary rule ASTs before matching proper.
- Shares hidden-variable conventions with `iso_compile` and context/plus semantics with `insert_plus`.
- Returns extra metavariable declarations along with the transformed rule via `apply_isos`, allowing downstream consumers to register iso-introduced metavariables.
- Uses line recomputation at the end, so later error reporting and matching rely on its rewritten positions.

## Risks
- The module is large, highly stateful, and full of impossible-case `failwith`s, making it sensitive to AST evolution.
- Matching semantics depend on many subtle flags: purity, context requirements, sgrep mode, whencode allowances, and iso application limits.
- Several pattern forms are explicitly unsupported in isomorphisms, eg meta function IDs, some list metavariables, disjunctions inside iso patterns, and certain whencode combinations.
- Position handling is heuristic and mutable; comments note offset reuse and other compromises.
- The rewrite path can introduce duplicate or mixed code if copy/merge invariants break, especially around plus propagation and minusification.

## Test/build signals
- The file contains extensive warning and failure reporting (`show_iso_failures`, `verbose_iso`, `interpret_reason`), indicating heavy reliance on integration/debug-driven validation.
- `iso_limit` is explicitly enforced to cap runaway rewrites, which is a strong operational safeguard.
- The `.mli` exposes only `apply_isos`, `rebuild_mcode`, the isomorphism type, and `verbose_iso`, keeping most complexity internal while allowing end-to-end tests to target the public transformation boundary.
