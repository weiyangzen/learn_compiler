# Research: sources/coccinelle/parsing_cocci/lexer_cocci.mli

## Purpose
This interface exposes the main semantic-patch lexer. It carries lexer state for line tracking, line-type handling, metavariable registration, and token production for `Parser_cocci_menhir`.

## Important APIs/data structures
- Error and text helpers: `Lexical`, `tok`, `lexerr`, `drop_spaces`.
- Mutable lexer state: `line`, `file`, `logical_line`, `current_line_type`, `prev_plus`, `line_start`, `current_line_started`, `col_zero`, `started_line`, `pm`.
- Line-type functions: `get_current_line_type`, `contextify`, `reset_line`, `start_line`, `pass_zero`, `opt_reverse_token`, `add_current_line_type`, and the `check_*_linetype` validators.
- Include/comment helpers: `process_include`, `check_comment`.
- Lexer mode/type registries: `metavariables`, `all_metavariables`, `type_names`, `attr_names`, `declarer_names`, `iterator_names`, `symbol_names`, `rule_names`.
- Token producers: `check_var`, `id_tokens`, `mkassign`, `token`, `metavariable_decl_token`.
- Lifecycle hooks: `init`, `post_init`, `reinit`, `spinit`, `include_init`.
- Literal scanners: `char`, `restchars`, `string`, `comment`.

## Control flow
The signature shows a stateful lexer lifecycle:
1. initialization functions seed mutable tables and mode flags,
2. `token` or `metavariable_decl_token` emits `Parser_cocci_menhir.token` values from a `Lexing.lexbuf`,
3. line-state helpers maintain logical/current line classification while lexing patch syntax,
4. identifier helpers consult registration tables to classify names as metavariables, type names, attributes, iterators, or ordinary identifiers,
5. literal/comment helpers parse embedded strings and comments with source-position tracking.

## Dependencies
- Publicly depends on `Lexing`, `Data.line_type`, `Data.clt`, and `Parser_cocci_menhir.token`.
- Also exposes `Ast_cocci.arithOp` through `mkassign`.

## Integration points
- This lexer is the direct front end for the Menhir parser.
- The mutable registration tables show tight integration with earlier metavariable declarations and contextual keyword classification.
- Include processing and patch/match mode tracking indicate it mediates syntax that is more complex than a normal C lexer.

## Risks
- The interface exposes a large amount of mutable global state, so call ordering and reinitialization discipline are critical.
- Because parser token constructors are part of the signature, grammar changes propagate here immediately.
- Separate initialization routines (`init`, `post_init`, `reinit`, `spinit`, `include_init`) suggest multiple entry modes that can be mis-sequenced.

## Test/build signals
- Generated parser-token types in the signature mean lexer and Menhir grammar must stay synchronized at build time.
- The rich set of state/reset functions indicates regression testing is likely needed around includes, line typing, and metavariable declarations.
- `Lexical` plus many line-type checks provide strong runtime diagnostics when malformed SmPL is encountered.
