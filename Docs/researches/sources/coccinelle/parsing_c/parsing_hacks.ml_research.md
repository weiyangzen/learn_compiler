# Research: sources/coccinelle/parsing_c/parsing_hacks.ml

## Purpose
This is the parser's heuristic CPP adaptation layer. It rewrites token streams to cope with real-world C/C++ preprocessor idioms, macro declarations, format strings, undisciplined `#ifdef` patterns, template syntax, and contextual ambiguities that the grammar alone cannot handle.

## Important APIs/Data Structures
- Regexes and counters: `regexp_macro`, `regexp_annot`, `ifdef_paren_cnt`.
- Main token transforms: `fix_tokens_define`, `fix_tokens_ifdef`, `fix_tokens_strings`, `fix_tokens_cpp`, `convert_templates`, `choose_qualtype`, `fix_comma_init`.
- Recovery helpers: `comment_until_defeol`, `drop_until_defeol`, `tokens_include`.
- AST post-pass: `cpp_ifdef_statementize`.
- Lookahead engine: `lookahead`/`lookahead2`.
- Internal grouped-token processing relies on `Token_views_c` structures such as ifdef groups, parenthesized groups, braces, and lines.

## Control Flow
- `fix_tokens_define` first canonicalizes `#define`/`#undef` lines, marks macro names specially, and injects `TDefEOL`.
- `fix_tokens_cpp2` is the main full-stream pipeline:
  1. Wrap tokens as mutable `Token_views_c` records.
  2. Commentize explicit skip regions.
  3. Group and simplify ifdef structures, including function-header and mid-expression heuristics.
  4. Apply known macro definitions with `Cpp_token_c.apply_macro_defs`.
  5. Recompute context tags (`InFunction`, `InStruct`, etc.).
  6. Detect macro declaration, iterator, stringification, define-initializer, and higher-order macro patterns.
  7. Rebuild tokens with virtual positions.
- `lookahead2` is a second-stage online heuristic engine used while tokens are being fed to the parser. It handles typedef inference, macro classification, C++ constructor/template ambiguity, directive passing, and K&R parameter detection based on surrounding clean tokens.
- `cpp_ifdef_statementize` runs after parsing and groups flat `IfdefStmt` nodes into structured `IfdefStmt2` trees when all directives for a tag were preserved.

## Dependencies
- Depends on `Token_helpers`, `Token_views_c`, `Lexer_parser`, `Parsing_stat`, `Cpp_token_c`, `Lib_parsing_c`, `Ast_c`, `Parser_c`, `Data`, `Common`, `Flag`, and `Flag_parsing_c`.
- The implementation is intertwined with parser token variants and AST ifdef tags.

## Integration Points
- `parse_c.ml` invokes `fix_tokens_define`, `fix_tokens_ifdef`, `fix_tokens_cpp`, `fix_tokens_strings`, `lookahead`, and `cpp_ifdef_statementize`.
- `parse_string_c.ml` is used by `fix_tokens_strings`.
- `Lexer_parser` context APIs are read and mutated throughout the online heuristics.

## Risks
- This file is highly heuristic and order-dependent; comments repeatedly note that clause ordering matters.
- Many decisions are based on naming conventions, token shape, indentation, or limited lookahead, so false positives and false negatives are both possible.
- The module mutates tokens in place inside `Token_views_c` wrappers, which makes debugging cross-pass behavior harder.
- C++ handling is partial and layered on top of primarily C-oriented infrastructure.

## Test/Build Signals
- Numerous `Parsing_stat` counters instrument how often each heuristic fires, which is the strongest production signal in the file.
- Many functions are wrapped in `Common.profile_code`, confirming hot-path use.
- The heavy inline commentary documents known limitations, intended patterns, and why certain hacks exist.
