# Research: sources/coccinelle/parsing_cocci/free_vars.ml

## Purpose
`free_vars.ml` computes free-variable and used-after information for parsed SmPL rules, classifies metavariables as unitary/nonunitary/saved, propagates inheritance information, and annotates `Ast_cocci` nodes with the binding metadata required by later matching and CTL generation phases.

## Important APIs/Data Structures
- `collect_all_refs` is the public visitor for gathering all referenced metavariables.
- `free_vars` is the main entry point and returns metavariable declarations, rewritten rules, free-variable lists, negated-position summaries, used-after summaries, and per-rule position-variable lists.
- Helper passes include `collect_saved`, `collect_in_plus_term`, `collect_all_multirefs`, `classify_variables`, `collect_astfvs`, `collect_used_after`, and `get_neg_pos_list`.
- The implementation updates per-node fields such as `Ast.free_vars`, `Ast.minus_free_vars`, `Ast.fresh_vars`, `Ast.inherited`, `Ast.positive_inherited_positions`, and `Ast.saved_witness`.

## Control Flow
- Several visitor-based collectors first compute raw reference sets from minus/context code, plus code, position constraints, saved metavars, and fresh-id seeds.
- `collect_top_level_used_after` propagates inherited variables backward across rule boundaries, accounting for dropped rules and script-rule peculiarities.
- `collect_local_used_after` then computes per-minirule used-after information, distinguishing matched locals, fresh locals, and variables needed as fresh-id seeds.
- `classify_variables` uses occurrence counts plus used-after/plus-code presence to mark metavariables as `Saved`, `Unitary`, or `Nonunitary`, rebuilding the AST with updated classifications.
- `collect_astfvs` and `astfvs` finally rewrite rules and nested nodes so every relevant AST node carries free-variable metadata for downstream consumers.

## Dependencies
- Depends on `Ast_cocci`, `Visitor_ast`, and `Common`.
- Uses `Ast` helper APIs for constraint traversal, metadata extraction, AST rebuilding, and full-type mapping.
- Comments explicitly mention downstream use in `ctlcocciintegration`, indicating coupling to later CTL-related stages.

## Integration Points
- This pass should run after parsing and rule normalization, when each binding site is stable enough for classification.
- Later rule-matching and CTL generation rely on the per-node annotations produced here rather than re-deriving binding semantics.
- It also enforces semantic validity for position metavariables used positively and negatively in the same rule.

## Risks
- The logic is heavily state- and policy-rich, especially around fresh identifiers, inherited bindings, script rules, and saved witnesses.
- The implementation repeats some traversals for convenience; comments acknowledge inefficiency in nested-code processing.
- A large amount of behavior is encoded by conventions on `Ast` metadata fields, so schema changes in `Ast_cocci` can cause subtle semantic regressions.
- There are several hard failures for invalid position-variable usage and for unresolved inherited variables.

## Test/Build Signals
- Compile-time failures will catch many constructor changes because the visitors are explicit.
- High-value tests should cover disjunctions, script rules, inherited metavariables, fresh-id seeds, saved witnesses, dropped rules, and mixed positive/negative position constraints.
- Performance tests matter on large rule sets because this module performs multiple full-tree traversals.
