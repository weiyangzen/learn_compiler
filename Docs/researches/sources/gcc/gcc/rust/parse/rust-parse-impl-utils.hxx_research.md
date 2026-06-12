# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-utils.hxx

## Purpose
This file centralizes small parser utility methods for token consumption, token expectation, and coarse error recovery. It gives the larger parser implementation a consistent vocabulary for advancing the lexer and for skipping over broken syntax after a diagnostic.

## Important APIs/Data Structures
- `unexpected_token(const_TokenPtr)`: emits a generic unexpected-token diagnostic.
- `skip_after_semicolon()`, `skip_after_end()`, `skip_after_end_block()`, `skip_after_next_block()`, `skip_after_end_attribute()`: recovery helpers that discard tokens until a structural boundary.
- `skip_token()`, `skip_token(TokenId)`, `skip_token(const_TokenPtr)`: direct and checked token advancement helpers.
- `maybe_skip_token(TokenId)`: conditional skip without reporting an error on mismatch.
- `expect_token(TokenId)` and `expect_token(const_TokenPtr)`: checked consumption primitives that emit diagnostics and return null on mismatch.
- `done_end_or_else()` and `done_end()`: lookahead predicates used by higher-level grammar loops.

## Control Flow
The file is organized around short wrappers over `lexer.peek_token()` and `lexer.skip_token()`. The `expect_token` overloads implement the core branch pattern: compare the current token against an expected id or token shape, consume on success, otherwise emit `"expecting ... but ... found"` and return null. The `skip_token` overloads build directly on those expectations.

Recovery helpers are all loop-driven. `skip_after_semicolon()` consumes until `;` or EOF, then consumes the semicolon if present. `skip_after_end()` stops at `}` or EOF. `skip_after_end_block()` tracks brace depth starting from an already-entered block. `skip_after_next_block()` first searches for the next `{`, then delegates to `skip_after_end_block()`. `skip_after_end_attribute()` stops before `]`, intentionally leaving the closing bracket for the caller.

## Dependencies
- Includes `rust-parse.h` and depends on the `Parser` template declaration found there.
- Uses token ids such as `SEMICOLON`, `LEFT_CURLY`, `RIGHT_CURLY`, `RIGHT_SQUARE`, `ELSE`, and `END_OF_FILE` from the token subsystem.
- Emits `Error` objects through `add_error()` and token descriptions via `get_token_description()`.
- Uses `const_TokenPtr` and lexer lookahead/skip operations supplied by the parser’s managed token source.

## Integration Points
These helpers are reused across the main parser implementation in `rust-parse-impl.hxx`. They are part of the parser’s control skeleton rather than a separate module: most higher-level item, statement, and type parsers rely on them to enforce expected punctuation and to recover after local failures. The end predicates also support loops that parse comma-separated or block-scoped constructs.

## Risks
- Recovery is deliberately lossy and mostly delimiter-based; it can skip large portions of input and may hide the original point where parsing could have resumed.
- `skip_after_end_block()` assumes the parser is already inside a block and starts brace depth at 1. Calling it at the wrong time will overshoot.
- `skip_after_end_attribute()` intentionally does not consume `]`; callers that assume a full recovery step can accidentally reprocess the same token.
- The file comments flag `unexpected_token()` as apparently unused, which can indicate dead code or an incomplete cleanup.

## Test/Build Signals
There are no explicit tests in this file. The main build signal is that these are template definitions intended for inclusion by the parser implementation, not separate compilation units. Error handling is diagnostic-based and null/boolean-return based, which means parser tests elsewhere would need to assert both recovery behavior and emitted errors rather than exceptions or status codes alone.
