# Research: sources/coccinelle/parsing_c/parse_string_c.mli

## Purpose
This interface exposes the format-string token splitter used by the parser when it wants more structure than a plain string literal token.

## Important APIs/Data Structures
- `parse_string : (string * Ast_c.isWchar) -> Ast_c.info -> Parser_c.token list`
- The interface comment documents an important semantic detail: the returned token list is reversed.

## Control Flow
- Callers pass a raw string payload plus source info and receive a token stream suitable for reinsertion into the parser pipeline.
- The interface leaves all fallback behavior and format detection in the implementation.

## Dependencies
- Depends on `Ast_c.isWchar`, `Ast_c.info`, and `Parser_c.token`.

## Integration Points
- `Parsing_hacks.fix_tokens_strings` is the intended caller.
- Any alternative parser entry point wanting printf-aware tokenization would use the same API.

## Risks
- The reversed return order is a hidden sharp edge for any new caller.
- The narrow interface does not advertise error behavior, so callers must know the implementation constraints indirectly.

## Test/Build Signals
- The concise signature is easy to type-check and hard to misuse at the type level.
- No explicit test harness or diagnostics are exposed.
