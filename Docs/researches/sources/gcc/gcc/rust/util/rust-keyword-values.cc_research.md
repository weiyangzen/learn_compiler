# Research: sources/gcc/gcc/rust/util/rust-keyword-values.cc

## Purpose
This file materializes the Rust keyword tables declared in `rust-keyword-values.h`, producing both a string-to-token map and a set of keyword strings.

## Important APIs/data structures
- Local helper `get_keywords()` builds `std::map<std::string, TokenId>`.
- `const std::map<std::string, TokenId> Keywords::keywords_tokens`.
- `const std::set<std::string> Keywords::keywords`.
- Both use macro expansion over token/keyword lists from `rust-token.h` and `RS_KEYWORD_LIST`.

## Control flow
- `get_keywords()` expands the token list macros into initializer entries `{key, tok}` and returns the finished map.
- `Keywords::keywords_tokens` stores that returned map as a constant.
- `Keywords::keywords` similarly expands the list into a constant set of strings.

## Dependencies
- Includes `rust-keyword-values.h` and `rust-token.h`.
- Relies on token-list macros being the single source of truth for token IDs and keyword spellings.

## Integration points
- Supports lexer/parser keyword recognition and any later logic that wants to ask whether a string is a Rust keyword.
- Because `RS_KEYWORD_LIST` includes multi-token constructs such as `"$crate"` and `"'static"`, this table bridges lexical token definitions and higher-level language keywords.

## Risks
- Macro-driven generation keeps the tables synchronized with token lists, but macro expansion errors can be hard to debug.
- The `keywords` set includes keywords across editions as encoded by the macro lists; edition-specific filtering must happen elsewhere.

## Test/build signals
- No selftests are embedded.
- Compile-time table generation is simple, so correctness mostly depends on the upstream macro lists and lexer/parser tests.
