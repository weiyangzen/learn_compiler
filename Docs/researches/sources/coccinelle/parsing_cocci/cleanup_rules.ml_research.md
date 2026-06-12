# Research: sources/coccinelle/parsing_cocci/cleanup_rules.ml

## Purpose
`cleanup_rules.ml` removes semantic rules or substructures that can no longer apply because they depend on already-dropped rules. It performs a post-conversion pruning pass over `Ast_cocci.rule_with_metavars` values and updates the dropped-rule list transitively.

## Important APIs/Data Structures
The exported API is `cleanup_rules`. Internally, the module uses mutable `dropped` and `drop_stack` references to propagate failure state while rebuilding trees. Core helpers are `run_loop`, `set_failed`, `check_failed`, `check_pos`, and a family of rebuild hooks for identifiers, expressions, types, declarations, statements, and attributes. It relies on `Ast.Meta*` nodes, `MetaPos` payloads, and `listlen` metadata to detect references to dropped rules.

## Control Flow
`cleanup_rules` seeds the global dropped-rule set, then folds over all rules. Script rules pass through untouched, while `CocciRule` nodes are rebuilt with `do_cleanup`, a visitor that marks the current branch as failed whenever it finds a metavariable or position reference tied to a dropped rule. `run_loop` filters alternative lists such as disjunctions, declarations, and statement-dots, collapsing empty results and converting failed non-`+` nests into plain dots when appropriate. If the top-level branch fails, the whole rule is removed and its name is appended to the dropped list.

## Dependencies
The module depends directly on `Ast_cocci` and `Visitor_ast`. It is downstream of `ast0toast` because it only understands semantic `Ast` constructors, and it uses the semantic rule taxonomy from `ast_cocci` extensively.

## Integration Points
This pass fits after dependency analysis has identified an initial `string list` of dropped rule names. Its output pair, `(cleaned_rules, updated_dropped)`, is designed for iterative pipeline use where removing one rule can force later rules to be dropped as well. It also preserves script rules, so mixed rule streams can be processed in one call.

## Risks
The pass uses mutable global state during traversal, so correctness depends on disciplined stack management. A missed `drop_stack` push/pop would silently corrupt pruning decisions. The logic also assumes some optional forms should be preserved unchanged (`Opt*` variants), which could hide unresolved dependencies if upstream semantics around optional branches evolve.

## Test/Build Signals
The file has no inline tests, but comments and control flow indicate clear regression targets: rule dropping by metavariable reference, position-variable invalidation, disjunction shrinking, and `Nest` to `Dots` fallback when zero-or-more nests lose all content. Build breakage risk is moderate because the visitor hooks pattern-match many `Ast_cocci` variants directly.
