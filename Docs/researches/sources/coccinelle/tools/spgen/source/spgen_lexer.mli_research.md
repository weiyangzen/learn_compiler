# Research: sources/coccinelle/tools/spgen/source/spgen_lexer.mli

## Purpose
Publishes the generated lexer interface for `spgen` config files, including token types and helper functions for line/column-aware error reporting.

## Important APIs/Data Structures
- `type attribute = Org ... | Report ...`
- `type part = Description | Limitations | Keywords | Confidence | Comments | Options | Authors | Url | Rule`
- Mutable position table `table`
- Lexer entry points `token`, `comment`, `cocci_rule`, `format_string`
- Error helpers `get_start_line`, `get_column`, `get_position_str`, `error`, `illegal`

## Control Flow
The lexer surface tokenizes top-level config entries, nested rule bodies, and Python-style format strings used for org/report messages.

## Dependencies
Uses `Lexing.lexbuf` and project-provided absolute-character position tables.

## Integration Points
Consumed directly by `spgen_config.ml`, which layers semantic validation on top of these lexical tokens.

## Risks
Only the `.mli` is listed here, so the exact lexical rules are hidden. Consumers depend on token shapes staying consistent with the config parser’s expectations.

## Test/Build Signals
Config parsing success and regression tests using `.config` fixtures indirectly validate the lexer contract.
