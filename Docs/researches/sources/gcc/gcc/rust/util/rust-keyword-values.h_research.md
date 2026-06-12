# Research: sources/gcc/gcc/rust/util/rust-keyword-values.h

## Purpose
This header defines the Rust keyword constant tables and extends the token-keyword list with multi-token keyword spellings used by the frontend.

## Important APIs/data structures
- `RS_KEYWORD_LIST` appends custom keyword-like tokens to `RS_TOKEN_LIST`, including:
  - `DOLLAR_CRATE -> "$crate"`
  - `PATH_ROOT -> "{{root}}"`
  - `STATIC_LIFETIME -> "'static"`
  - `UNDERSCORE_LIFETIME -> "'_"`
- `Values::Keywords`
  - `keywords_tokens`
  - `keywords`
  - one `static constexpr` member per keyword token generated from the macro list
- `Values::WeakKeywords` constants for contextual/weak keywords like `auto`, `macro_rules`, `union`, and `yeet`.

## Control flow
- The header itself is declarative but uses macro expansion heavily to define constants in a single place.

## Dependencies
- Includes `rust-token.h`.

## Integration points
- `rust-keyword-values.cc` consumes these macros to instantiate runtime tables.
- Lexer/parser code can use the constants and tables for edition-aware or contextual keyword handling.

## Risks
- Macro-heavy declarations can obscure what the final constant set actually is without preprocessing.
- Weak keywords are just strings here; the logic deciding when they behave like identifiers vs keywords must live elsewhere.

## Test/build signals
- No embedded tests.
- Macro and table mismatches would usually surface during compilation of `rust-keyword-values.cc` or parser users.
