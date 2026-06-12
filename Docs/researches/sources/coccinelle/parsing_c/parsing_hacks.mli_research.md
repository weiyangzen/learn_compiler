# Research: sources/coccinelle/parsing_c/parsing_hacks.mli

## Purpose
This interface exposes the parser's heuristic token-rewriting and ifdef-shaping toolkit.

## Important APIs/Data Structures
- Regexes/counter: `regexp_macro`, `regexp_annot`, `ifdef_paren_cnt`.
- Token filters and rewrites: `filter_cpp_stuff`, `insert_virtual_positions`, `fix_tokens_ifdef`, `fix_tokens_strings`, `fix_tokens_cpp`, `fix_tokens_define`, `fix_comma_init`, `convert_templates`, `choose_qualtype`.
- Lookahead API: `lookahead`.
- CPP/include helpers: `drop_until_defeol`, `comment_until_defeol`, `tokens_include`.
- AST ifdef post-pass: `cpp_ifdef_statementize`.

## Control Flow
- The API implies a staged token pipeline: define normalization, CPP/macro rewriting, optional string expansion, online lookahead, then AST-level ifdef regrouping.
- `lookahead` explicitly consumes future and past token slices, confirming that some decisions happen during parser feeding rather than as a one-shot preprocessing pass.

## Dependencies
- Signatures reference `Token_views_c.token_extended`, `Parser_c.token`, `Cpp_token_c.define_def`, `Ast_c.info`, and `Ast_c.program`.

## Integration Points
- `parse_c.ml` is the main consumer, but any alternative parser frontend must respect this staging if it wants compatible behavior.
- `tokens_include` supports the parser's include-directive special handling contract.

## Risks
- The interface is broad and heuristic-heavy, so external callers can easily depend on implementation-specific token forms.
- Mutable globals like `ifdef_paren_cnt` expose stateful behavior across parse runs.

## Test/Build Signals
- The `.mli` clearly partitions token-level and AST-level hack APIs.
- No tests are defined here; compile-time typing is the only direct build signal.
