# Research: sources/coccinelle/tools/spgen/source/meta_variable.ml

## Purpose
Extracts the metavariables actually used in a minus-rule AST, normalizes them into printable declarations, and supports inheritance rewriting for generated rules.

## Important APIs/Data Structures
- Internal `meta_variable = string * (string * string) * string`
- `MVSet` removes duplicates and imposes output ordering
- Public helpers `make`, `get_rule`, `get_name`, `tostring_mv`, `inherit_rule`, `print_list`, `extract`
- `metavar_combiner` is the core `Visitor_ast0`-based extractor

## Control Flow
The module defines string/constraint formatting helpers, then builds a visitor that recognizes meta expressions, IDs, statements, declarations, fields, list metavariables, seeds, attached positions, and some type-derived dependencies. `extract` folds that visitor over the minus-rule top-level nodes and returns a sorted unique list.

## Dependencies
Uses `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, `Visitor_ast0_types`, `Ast_tostring`, `Ast0toast`, `Common`, and `Str`.

## Integration Points
Consumed by `context_rule`, `rule_header`, `script_rule`, and `user_input` to declare inherited metavariables and script-format arguments correctly.

## Risks
Several AST cases are unsupported or intentionally skipped, including `"as"` metavariables and some named-type handling. Because extraction is reconstructed instead of using parser-declared metavars, missing cases can silently under-declare generated rules.

## Test/Build Signals
Indirect coverage comes from successful generation of parsable SmPL and regression comparisons against expected output.
