# Research: sources/coccinelle/tools/spgen/source/spgen_config.ml

## Purpose
Parses local `spgen` config files into structured `User_input` values and provides default/global configuration entry points.

## Important APIs/Data Structures
- `lex_config` accumulates lexer tokens into config fields and rule blocks
- `parse` lexes a file using `Spgen_lexer`
- `parse_msgs`, `add_rule`, `add_rules`, `make`
- Public `parse_local`, `parse_default`, `parse_global`

## Control Flow
The module initializes lexer line/column tables, tokenizes the config file, validates rule references against known patch-rule names, checks format-string metavariable counts, builds `User_input.t`, and returns either configured or default settings.

## Dependencies
Uses `User_input`, `Spgen_lexer`, `Common`, `Lexing`, and `Globals`.

## Integration Points
`spgen.ml` calls this module for default, local, and nominally global configuration loading.

## Risks
`parse_global` is still a stub returning hardcoded defaults. Local parsing also assumes lexer tokenization stays aligned with the documented config syntax.

## Test/Build Signals
Regression tests that use `.config` files exercise `parse_local`. There is no dedicated test for `parse_global` because it is not implemented.
