# Research: sources/gcc/gcc/rust/lex/rust-token.cc

## Purpose
This file implements token metadata and formatting for the Rust lexer. It turns `TokenId` values into human-readable descriptions, identifies keyword tokens, normalizes identifier/lifetime text to NFC, and reconstructs token spellings for diagnostics or debug output.

## Important APIs/data structures
- `get_token_description(TokenId)` returns user-facing descriptions from the `RS_TOKEN_LIST` x-macro table.
- `token_id_to_str(TokenId)` returns enum constant names for debugging.
- `token_id_is_keyword(TokenId)` and `token_id_keyword_string(TokenId)` recognize keyword tokens and expose their canonical spellings.
- `get_type_hint_string(PrimitiveCoreType)` maps numeric/type-hint enums to text.
- `nfc_normalize_token_string(location_t, TokenId, const std::string&)` normalizes identifier and lifetime strings through `Utf8String`.
- `Token::get_type_hint_str()`, `Token::make_identifier(const Identifier&)`, and `Token::as_string()` provide the main `Token`-level behavior defined outside the header.
- Local helper `escape_special_chars` escapes control characters and quotes for string/char token rendering.

## Control flow
- The first four functions are x-macro driven switch statements over `TokenId`, keeping the table in sync with `rust-token.h`.
- NFC normalization only runs for `IDENTIFIER` and `LIFETIME`; all other token payload strings are returned unchanged.
- `Token::as_string()` branches on token kind:
  - quoted rendering for string/byte/raw-string and char/byte-char literals,
  - prefixed rendering for lifetimes,
  - explicit `::` handling for scope resolution,
  - suffix reattachment for typed int/float literals,
  - plain `get_str()` or description fallback for the rest.

## Dependencies
- Includes `rust-token.h`, diagnostics, Unicode support, and `rust-ast.h` for the `Identifier` adapter.
- Uses `Utf8String` NFC normalization utilities from `rust-unicode.h`.

## Integration points
- Lexer token factories depend on this file for normalization and later stringification.
- Diagnostics, debug dumps, and any textual round-tripping of tokens use `get_token_description`, `token_id_to_str`, and `Token::as_string()`.
- Parser or semantic code using keyword checks indirectly relies on `token_id_is_keyword()` semantics.

## Risks
- The x-macro approach keeps definitions centralized but requires every consumer to preserve the macro contract; a malformed token table entry would affect many switch functions at once.
- `RAW_STRING_LITERAL` rendering always uses `r\"...\"` without reconstructing original hash counts, so `as_string()` is a normalized representation rather than a faithful source round-trip.
- Identifier normalization failures escalate to internal errors, which is appropriate only if earlier UTF-8 validation guarantees valid inputs.

## Test/build signals
- Compile-time consistency with `RS_TOKEN_LIST` is the main build signal.
- Runtime signals appear in diagnostics and lexer dumps. Regressions would show as wrong token names, missing keyword recognition, or mis-rendered literals.
