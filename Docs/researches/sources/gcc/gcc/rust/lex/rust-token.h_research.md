# Research: sources/gcc/gcc/rust/lex/rust-token.h

## Purpose
This header defines the Rust lexer token model: primitive type-hint enums, the complete `TokenId` catalog via x-macros, token utility declarations, and the `Token` class with factory methods and accessors.

## Important APIs/data structures
- `PrimitiveCoreType` enumerates Rust primitive types plus special lexer hints such as `CORETYPE_PURE_DECIMAL` and `CORETYPE_UNKNOWN`.
- `RS_TOKEN_LIST` is the master token table containing punctuation, delimiters, literals, doc comments, and reserved keywords across editions.
- `TokenId` is generated from that macro table.
- `TokenPtr` and `const_TokenPtr` are `std::shared_ptr` aliases used throughout the parser/lexer boundary.
- Utility declarations include `get_token_description`, `token_id_to_str`, `token_id_is_keyword`, `token_id_keyword_string`, `get_type_hint_string`, and `nfc_normalize_token_string`.
- `Token` stores `TokenId token_id`, `location_t locus`, `std::string str`, and `PrimitiveCoreType type_hint`, and exposes static factories such as `make`, `make_identifier`, `make_int`, `make_float`, `make_string`, `make_char`, `make_byte_char`, `make_byte_string`, `make_raw_string`, `make_inner_doc_comment`, `make_outer_doc_comment`, and `make_lifetime`.
- `Token` query helpers include `get_id()`, `get_locus()`, `get_str()`, `get_type_hint()`, `is_literal()`, `should_have_str()`, `is_pure_decimal()`, `as_string()`, and debug/diagnostic wrappers.

## Control flow
- Tokens are immutable after construction except for `set_locus()`.
- Factory methods hide the private constructors and ensure payload normalization happens during token creation.
- `get_str()` first special-cases keywords, then validates that the token kind should actually carry a string before exposing the payload.
- `get_type_hint()` intentionally erases `CORETYPE_PURE_DECIMAL` back to `CORETYPE_UNKNOWN` for external consumers, preserving pure-decimal detection as a separate predicate.

## Dependencies
- Includes system, line-map, Unicode, and diagnostics headers.
- Depends on forward-declared `Identifier` and `Codepoint`/`location_t` types supplied by other Rust frontend headers.
- Adds a `std::hash<Rust::PrimitiveCoreType>` specialization for use in hash containers.

## Integration points
- The lexer produces `TokenPtr` instances through these factories.
- The parser and later semantic stages inspect `TokenId`, location, payload strings, and numeric type hints through this interface.
- Diagnostics and debug tooling use `as_string()` and the description helpers declared here.

## Risks
- The token catalog is large and semantically dense; changing `RS_TOKEN_LIST` affects enum order, keyword recognition, descriptions, and potentially parser assumptions.
- `Token` uses `shared_ptr` rather than value semantics, which simplifies queue manipulation but makes ownership more implicit across parser/lexer code.
- `CORETYPE_PURE_DECIMAL` is intentionally hidden by `get_type_hint()`, so callers that care about tuple-index-style pure decimals must remember to use `is_pure_decimal()`.

## Test/build signals
- Compile-time breakage is likely if token table macros, factory declarations, or location/Unicode dependencies drift.
- Runtime validation comes from the lexer, parser, and diagnostic formatting rather than dedicated tests in this header.
