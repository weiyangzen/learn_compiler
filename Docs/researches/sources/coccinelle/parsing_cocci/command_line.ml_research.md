# Research: sources/coccinelle/parsing_cocci/command_line.ml

## Purpose
`command_line.ml` turns an inline semantic patch passed through `-sp` or `--sp` into a temporary `.cocci` file and rewrites the argument vector to use `--sp-file`. It is a command-line convenience layer for short patch snippets.

## Important APIs/Data Structures
The main API is `command_line`. Supporting functions are `starts_with`, `ends_with`, `split_when`, `find_metavariables`, `find_when_dots`, `add_stars`, `add_spaces`, `reparse`, and `tokenize`. The logic operates entirely on tokenized `string list` data produced by `Lexer_cli.token` and `Lexer_cli.pretty_print`.

## Control Flow
`command_line` scans argv for `-sp` or `--sp`. If absent, it returns the original list unchanged. If present, it tokenizes the following inline patch string, heuristically infers metavariable declarations from uppercase tokens or `name:type...:` syntax, inserts line breaks around `when` and `...` forms, prepends `"* "` markers where needed, renders a complete `@@ ... @@` semantic patch, writes it to a temp file, prints the generated patch, and returns a rewritten argv containing `--sp-file <tempfile>`.

## Dependencies
The module uses `Str.bounded_split`, `Common.split_when`, `Common.new_temp_file`, `Lexing`, and the external lexer module `Lexer_cli`. It does not depend on the AST modules directly, because it operates before parser construction.

## Integration Points
This module sits at the very front of the CLI pipeline. Its output can then be fed through the same file-based path as ordinary semantic patches, where modules like `cocci_args`, `comm_assoc`, `check_meta`, and `ast0toast` take over later.

## Risks
The transformation is intentionally heuristic. The code assumes a simplified token grammar, infers metavariables from uppercase identifiers, and emits declarations as text rather than structured AST nodes. That makes it useful for convenience but potentially brittle for edge-case syntax, especially with complex colon usage or unusual tokens.

## Test/Build Signals
The implementation prints the generated patch and writes a temp file, both of which are observable integration points for tests. Useful cases include simple uppercase metavariables, explicit typed metavariables, `when` clauses around dots, and failure when `--sp` is present without an argument.
