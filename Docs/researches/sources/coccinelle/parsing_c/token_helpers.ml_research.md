# Research: sources/coccinelle/parsing_c/token_helpers.ml

## Purpose
`token_helpers.ml` is the central utility layer for `Parser_c.token`. It classifies tokens, matches simple token patterns used by parsing hacks, extracts and rewrites token metadata, and converts tokens to stable string/location forms.

## Important APIs/data structures
- Predicate families:
  - whitespace/comment: `is_space`, `is_just_comment`, `is_comment`, `is_not_in_ast`, `is_real_comment`
  - CPP: `is_cpp_instruction`, `is_cpp_else`, `is_cpp_endif`, `is_escaped_newline`
  - structure/synchronization: `is_eof`, `is_eom`, `is_statement`, `is_start_of_something`, `is_binary_operator`, `is_stuff_taking_parenthized`, `is_opar`, `is_cpar`, `is_ident_like`
- Pattern matchers:
  - `match_simple_if_else`
  - `match_cpp_simple_ifdef_endif`
  - `match_cpp_simple_ifdef_else_endif`
- Metadata access/transform:
  - `info_of_tok`
  - `visitor_info_of_tok`
  - `linecol_of_tok`, `line_of_tok`, `col_of_tok`, `pos_of_tok`, `str_of_tok`, `string_of_token`, `file_of_tok`, `pinfo_of_tok`
  - `is_origin`, `is_expanded`, `is_fake`
- Helpers:
  - `is_same_line_or_close`
  - `filter_out_escaped_newline`

## Control flow
- The module starts with a large set of classification functions implemented as token-pattern matches over `Parser_c.token`.
- The `match_*` helpers split token lists around `else`/`endif` boundaries, but only for deliberately simple unnested cases used by “nasty undisciplined CPP” handling.
- `info_of_tok` and `visitor_info_of_tok` are exhaustive token dispatchers over the full parser token type:
  - `info_of_tok` extracts the `Ast_c.info`-compatible payload from every token constructor.
  - `visitor_info_of_tok` rebuilds tokens after applying an info-mapping function, preserving constructor-specific payload shapes.
- Accessors derive line/column/file/string fields from `info_of_tok`, while `string_of_token` provides a stable constructor-name rendering for diagnostics.

## Dependencies
- `Parser_c`: full parser token vocabulary.
- `Common`: list splitting helpers, exception helpers, regex utilities.
- `Ast_c`: line/column/string/file extraction from token info.
- `Str`: used for comment end-line computation.

## Integration points
- `token_views_c` depends on these helpers for token position caches, comment conversion, grouping heuristics, and EOF safety.
- Parser recovery and diagnostics use `is_start_of_something`, `is_ident_like`, and `string_of_token`.
- Any code that needs to rewrite token positions or normalize token streams can use `visitor_info_of_tok`.
- `filter_out_escaped_newline` supports CPP-expression parsing by removing backslash-newline tokens before expression parsing.

## Risks
- `info_of_tok` and `visitor_info_of_tok` must track the full `Parser_c.token` definition exactly; token-constructor drift will break compilation or silently leave gaps if not updated carefully.
- Many helpers encode parsing heuristics rather than formal grammar semantics, especially the simple `if/else` and `ifdef/else/endif` matchers.
- `string_of_token` is manually enumerated and can fall out of sync with the parser token set.
- Fake token handling (`TTODO`) raises exceptions, so unexpected synthetic tokens can crash callers.

## Test/build signals
- No standalone tests are defined here.
- Strong build-time signal comes from exhaustive pattern matching over `Parser_c.token`; token vocabulary changes should force updates here.
- Runtime signals come indirectly from parser recovery, fuzzy token grouping, and debug output in `test_parsing_c.ml`.
