# Research: sources/coccinelle/parsing_cocci/get_constants.ml

## Purpose
`get_constants.ml` extracts characteristic constants from the minus side of semantic patches so the engine can cheaply preselect candidate source files. It also tracks plus-side introduced constants and rule dependencies to avoid overclaiming guaranteed matches.

## Important APIs/Data Structures
- `get_constants : Ast_cocci.rule list -> string list list` is the exported rule-by-rule extractor.
- `get_minus_constants` is a configurable visitor used to gather representative constants from expressions, declarations, statements, and other AST nodes.
- `get_all_minus_constants` gathers every minus-token constant for subtraction against newly introduced plus constants.
- `get_plus_constants` scans replacement/addition payloads embedded in mcode kinds.
- `check_inherited` detects whether a rule depends on inherited metavariables from other rules, suppressing standalone constant extraction.
- `dependent` evaluates rule dependency formulas such as `Dep`, `AntiDep`, `AndDep`, and `OrDep`.

## Control Flow
- `rule_fn` walks the top-level fragments of a single rule, collecting representative minus constants, all minus constants, and plus-introduced constants, then updates an `in_plus` set carried across rules.
- `get_constants` folds over rules in order, skipping script rules, honoring explicit dependencies, and suppressing extraction when inherited metavariables mean the rule cannot stand alone.
- If a rule has no usable constant information, `No_info` aborts the whole collection and the function falls back to returning empty lists for all rules.

## Dependencies
- Depends on `Ast_cocci`, `Visitor_ast`, `Type_cocci`, `Common`, and parser flags such as `Flag.sgrep_mode2`.
- Traverses both explicit AST nodes and plus/minus payloads embedded inside `mcodekind` annotations.

## Integration Points
- Intended for file-selection or indexing stages that need coarse lexical signals before full semantic matching.
- The dependency and inherited-variable checks tie it to the multi-rule matching model rather than a purely local AST inspection.

## Risks
- The heuristic notion of “important constants” is intentionally approximate; comments note possible overcollection and imprecision.
- The fallback behavior on `No_info` is coarse: one no-info case zeroes all results.
- There are a few apparent typo-prone branches in the source, eg constructor-name spellings in comments/code around qualified access and `new`, which deserve scrutiny during compilation against current AST definitions.

## Test/Build Signals
- Regression tests should cover rules with dependencies, inherited metavars, plus-only creations, disjunctions, nested code, and `sgrep` mode.
- Because this pass is heuristic, tests should verify both presence and absence of constants in representative scenarios rather than exact traversal counts only.
- Compile-time constructor mismatches are useful here because the module matches many AST forms explicitly.
