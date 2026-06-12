# Research: sources/coccinelle/tools/spgen/source/rule_header.ml

## Purpose
Builds textual SmPL rule headers, including dependencies, isomorphism directives, existence/forall markers, and metavariable declarations.

## Important APIs/Data Structures
- Record `t = { first_line; meta_vars; meta_pos; last_line }`
- `tostring_dep` pretty-prints dependency trees with precedence handling
- `rule_declaration`, `generate`, `print`, `print_declaration`

## Control Flow
`generate` collects the header pieces into a record; `print` writes the first line, grouped metavariable declarations, position declarations, and final `@@` separator.

## Dependencies
Uses `Ast_cocci`, `Meta_variable`, and `Globals`.

## Integration Points
Used by `context_rule.ml` and `file_transform.ml` for both newly generated rules and rewritten declarations on original patch rules.

## Risks
Some header fields are stubbed as empty strings (`extends`, `expression`), implying the implementation does not yet expose all possible parser metadata.

## Test/Build Signals
Regression output and parseability checks confirm the generated header text is acceptable to `spatch`.
