# Research: sources/coccinelle/tools/spgen/source/user_input.ml

## Purpose
Stores, validates, formats, and serializes the user-specified metadata that drives generated `spgen` output and per-rule org/report messages.

## Important APIs/Data Structures
- `Confidence` module for `Low | Moderate | High`
- `Rule` module for per-rule renamed rule names and message metavariables
- Main record `t` containing description, limitations, keywords, comments, options, authors, URL, and rule map
- Helpers `count_format_vars`, `check_format_string`, `make_metavars`, `get_preface`, `get_rule`, `unparse`

## Control Flow
The module converts raw strings from config or interactive input into structured values, enforces uniqueness and naming rules, reconstructs preface comments for generated files, supplies defaults for missing rules, and can serialize the whole structure back into config syntax.

## Dependencies
Uses `Meta_variable`, `Map.Make(String)`, `Str`, `Stdcompat.String`, and `Globals`.

## Integration Points
Acts as the data model shared by `spgen_config.ml`, `spgen_interactive.ml`, `script_rule.ml`, and `spgen.ml`.

## Risks
Format-variable handling is string-based and Python-style `%` counting is only approximate to the supported config syntax. Rule-name collision checks also rely on generated-name conventions in `Globals`.

## Test/Build Signals
Indirectly exercised by config parsing, interactive saves, generated prefaces, and regression output matching.
