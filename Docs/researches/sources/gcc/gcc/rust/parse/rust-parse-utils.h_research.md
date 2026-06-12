# Research: sources/gcc/gcc/rust/parse/rust-parse-utils.h

## Purpose
This header provides small parser-facing utility types and inline predicates used during Rust syntax recognition. Its job is not to drive parsing directly, but to concentrate low-cost classification logic that multiple parser routines can reuse.

## Important APIs/Data Structures
- `Parse::AttributeBody`: a small struct bundling `AST::SimplePath path`, `std::unique_ptr<AST::AttrInput> input`, and `location_t locus` for attribute-body returns.
- `Parse::Utils::token_id_matches_delims(TokenId, AST::DelimType)`: checks whether a token id is the correct closing delimiter for a delimiter kind.
- `Parse::Utils::is_simple_path_segment(TokenId)`: recognizes tokens that can form a simple path segment, including `$crate` via `DOLLAR_SIGN`.
- `Parse::Utils::is_right_angle_tok(TokenId)`: classifies `>`, `>>`, `>=`, and `>>=` as right-angle-like tokens.
- `Parse::Utils::can_tok_start_type(TokenId)`: a broad predicate for whether a token may begin a Rust type production.

## Control Flow
All logic here is inline switch-based classification. `token_id_matches_delims()` maps `AST::DelimType` to the expected closing token. `is_simple_path_segment()` and `is_right_angle_tok()` collapse token families used in higher-level disambiguation. `can_tok_start_type()` encodes a large grammar-start set for type parsing, including paths, references, pointers, function types, trait objects, `impl`, `dyn`, and qualifiers such as `async`, `const`, `unsafe`, and `extern`.

## Dependencies
- Includes `rust-ast.h`.
- Uses `TokenId`, `location_t`, and many token enumerators from the parser/token layer included transitively through parser headers.
- Exposes helpers consumed by parser implementation files, especially token-tree parsing and type parsing.

## Integration Points
This header is an infrastructure layer for the parser implementation. Within the listed sources, `token_id_matches_delims()` is directly used by token-tree parsing and macro-definition parsing, and the right-angle helper aligns with the generic-closing-token hack in `rust-parse-impl.hxx`. The type-start predicate is a compact representation of grammar knowledge that likely supports disambiguation in type and expression parsing paths.

## Risks
- The helpers encode grammar assumptions in duplicated token sets. If tokenization or Rust grammar support changes, these switches can silently go stale.
- `is_simple_path_segment()` treats `DOLLAR_SIGN` as a proxy for `$crate`, which is pragmatic but intentionally approximate.
- `can_tok_start_type()` is necessarily conservative and may over-accept starters that require later disambiguation; callers must not treat it as proof of a valid full type.
- The delimiter matcher only handles closing delimiters, so misuse in opening-delimiter contexts would be incorrect.

## Test/Build Signals
There are no tests or build directives here. The main signal is that these are inline utilities meant to be cheap and widely included. Because the functions codify token classification, parser regression coverage should exercise delimiter matching, generic-angle tokenization, and type-starter disambiguation whenever the token set or Rust grammar support expands.
