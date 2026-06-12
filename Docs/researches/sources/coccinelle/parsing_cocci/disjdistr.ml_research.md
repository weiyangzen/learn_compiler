# Research: sources/coccinelle/parsing_cocci/disjdistr.ml

## Purpose
`disjdistr.ml` expands embedded disjunctions and conjunctions inside SmPL AST nodes into explicit alternative rule structures. Its job is to normalize ambiguous nested-or forms so later phases can reason over flatter rule elements and optionally track which isomorphisms were used.

## Important APIs/Data Structures
- `disj : Ast_cocci.rule_with_metavars list -> Ast_cocci.rule_with_metavars list` is the exported batch transformation.
- `disjmult2/3/4`, `disjmult`, `disjdots`, and `flatconcat` implement Cartesian-product style expansion with duplicate elimination.
- Families like `disjexp`, `disjty`, `disjdecl`, `disjfield`, `disjini`, and `disj_rule_elem` recursively distribute disjunction-bearing children.
- `Strip_ast` functions are used as canonicalizers so structurally equivalent alternatives are deduplicated after expansion.
- `collect_iso_info` and `collect_all_isos` annotate rule elements with isomorphism usage when `Flag.track_iso_usage` is enabled.

## Control Flow
- The module recursively descends through `Ast_cocci` terms, returning lists of alternative nodes rather than single rebuilt nodes.
- Simple nodes pass through unchanged; nodes with embedded disjunctive children use `disjmult*` helpers to form cross products of child alternatives.
- Explicit `Disj*` nodes flatten into concatenated alternative lists, while `Conj*` nodes remain grouped but have their children expanded.
- `disj_rule_elem` targets top-level rule-element forms and rewrites only the fields that can legitimately contain hidden disjunctions.
- `disj` applies this rebuilder to every `CocciRule`, preserving script rules, and optionally runs the iso-tracking pass afterward.

## Dependencies
- Depends on `Ast_cocci`, `Visitor_ast`, `Strip_ast`, and global `Flag.track_iso_usage`.
- Uses `Ast.get_isos`/`Ast.set_isos` metadata to retain isomorphism provenance.

## Integration Points
- Intended to run after parsing but before analyses that prefer explicit alternatives over nested disjunctive structure.
- Free-variable analysis and later matching code benefit from the normalization because they can inspect flatter rule variants.
- Isomorphism reporting depends on the optional metadata collected here.

## Risks
- Expansion is combinatorial; nested disjunctions can produce large alternative sets despite deduplication.
- Coverage is hand-maintained per AST constructor, so new constructors with hidden alternatives can stay undistributed if this module is not updated.
- Some constructs are intentionally left ambiguous, notably `NestExpr`, which the comments acknowledge.

## Test/Build Signals
- Compile-time pattern coverage helps catch AST evolution.
- Regression tests should cover nested disjunctions across expressions, declarations, parameters, template parameters, fields, and top-level rule elements.
- Performance tests are useful because worst-case behavior grows by Cartesian product.
