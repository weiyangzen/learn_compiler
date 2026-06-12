# Research: sources/coccinelle/parsing_cocci/safe_for_multi_decls.ml

## Purpose
`safe_for_multi_decls.ml` analyzes declaration and field transformations to decide whether they are safe to apply without splitting multi-declaration statements. It annotates semantic AST nodes with `safe_for_multi_decls` values based on whether modifications are limited to declared variables or complete removals.

## Important APIs/data structures
- Safety lattice helper `lub` combines `Ast.Safe`, `Ast.NoStorage`, and `Ast.Unsafe`.
- `all_removed_recursor`, `all_removed_decl`, `all_removed_field` detect full removals versus partial replacements.
- `contains_modif` traverses a `fullType` to detect modifications in embedded syntax.
- Specialized checks:
  `attr_arg`, `attribute`, `alignas`, `decl`, `anndecl`, `field`, `annfield`.
- `process` rebuilds top-level minirules with updated safety annotations.
- Public entry point:
  `safe_for_multi_decls : Ast_cocci.rule_with_metavars list -> Ast_cocci.rule_with_metavars list`.

## Control flow
- The module first defines a visitor that classifies whether a declaration/field is wholly removed, partially replaced, or has unsafe context edits.
- For declarations/fields not wholly removable, `decl` and `field` inspect storage specifiers, type fragments, end attributes, semicolons, and related wrappers to see whether modifications touch only the declarator position.
- Annotated declaration/field wrappers (`DElem`, `FElem`) additionally check fake prefix mcodes; insertions before the declaration invalidate otherwise-safe cases.
- `safe_for_multi_decls` maps across rule-with-metavars pairs, skipping script rules and rewriting only `Ast.CocciRule` bodies through `process`.

## Dependencies
- Semantic AST and visitors: `Ast_cocci`, `Visitor_ast`.
- Utility helpers from `Common`.

## Integration points
- `parse_cocci.ml` invokes this pass after cleanup and before disjunction/free-variable analysis, so later stages can rely on the safety annotation.
- The comment references `parsing_c/danger.ml`, indicating downstream transformation logic consults this flag when deciding whether declaration splitting is necessary.

## Risks
- The safety analysis is heuristic and syntax-sensitive; new declaration forms or attributes can become silently misclassified if visitor cases are not updated.
- It relies on subtle distinctions in `mcodekind` replacement metadata, so upstream changes to patch-marker encoding could invalidate its assumptions.
- Some cases use negative logic (“safe unless this or that changed”), which makes omissions risky.

## Test/build signals
- Strong tests should cover plain declarators, storage/type changes, attribute changes, full deletions, and insertions before declarations.
- Since the pass only mutates annotations, integration tests need to inspect `safe_for_multi_decls` or observe downstream declaration-splitting behavior.
