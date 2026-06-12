# Research: sources/coccinelle/tools/spgen/source/globals.ml

## Purpose
Holds global naming/configuration state for `spgen`, along with shared rule-validation, dependency augmentation, and line-wrapping helpers.

## Important APIs/Data Structures
- Mutable defaults: `pos_name`, `rule_name`, `rule_counter`, `error_message`, `char_limit`
- Naming helpers: `get_context_name`, `get_disj_name`, `get_org_name`, `get_report_name`
- Dependency helpers: `add_patch_dependency`, `add_context_dependency`
- Validation helpers: `check_rule`, `extract_line`, `generate_rule`
- Formatting helpers: `pre_split`, `pre_split_opt`, `concat_limit_width`

## Control Flow
`init` resets global defaults per run. Other functions are pure helpers over stored defaults, except `generate_rule`, which consumes and increments `rule_counter`.

## Dependencies
Uses `Ast_cocci`, `Flag_parsing_c`, and `Str`.

## Integration Points
Referenced across nearly every `spgen` module for consistent naming, dependency policies, and generated-text formatting.

## Risks
The module is process-global mutable state. Re-entrancy and concurrent use would be unsafe without external isolation.

## Test/Build Signals
Regression output and parser success indirectly test these helpers, especially line wrapping and dependency rendering.
