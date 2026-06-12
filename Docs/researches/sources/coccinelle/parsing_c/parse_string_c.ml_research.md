# Research: sources/coccinelle/parsing_c/parse_string_c.ml

## Purpose
This module rewrites a C string literal into a token sequence that separates literal fragments from `%`-based printf format directives. It supports the parser's optional "parse format characters" mode.

## Important APIs/Data Structures
- `position = Before | After | Middle`: controls comment/position handling when synthesizing token infos.
- Token makers: `make_quote`, `make_pct`, `make_format`, `make_sub_string`.
- `update_info`: clones and offsets `Ast_c.info` records for synthetic tokens.
- `pct_split`: splits a raw string around format markers while respecting `%%`.
- `parse_middle`: converts the inside of a format string into `TSubString`, `TPct`, and `TFormat` tokens.
- `parse_string`: exported entry point returning a reversed token list.

## Control Flow
- `parse_string` first checks whether the string contains `%`.
- If so, it attempts `parse_middle`, wrapping the result with synthetic quote tokens at the beginning and end.
- If format parsing fails with `Parse_printf.Not_format_string`, or if no `%` exists, it falls back to a single `TString` token via `not_format_string`.

## Dependencies
- Uses `Parser_c` token constructors, `Ast_c.info`, `Token_annot`, `Common`, `Str`, and `Parse_printf`.
- Assumes input token info is an `OriginTok`; other info kinds mostly fail fast in `update_info`.

## Integration Points
- `Parsing_hacks.fix_tokens_strings` calls `Parse_string_c.parse_string` when full-file parsing is configured to expand format strings.
- Output tokens feed directly into `Parser_c`.

## Risks
- Synthetic info generation is strict and will fail on fake, expanded, or abstract line tokens in most branches.
- The function returns tokens in reverse order because that suits the caller, which is easy to misuse if reused elsewhere.
- Format detection is heuristic and only engages on strings containing `%`.

## Test/Build Signals
- The module has no embedded tests, but the clear fallback path to `TString` limits blast radius on unsupported inputs.
- Exceptions from `Parse_printf` are intentionally used as control flow for feature detection.
