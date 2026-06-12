# Research: sources/gcc/gcc/rust/util/rust-token-converter.cc

## Purpose
This file converts between gccrs lexer tokens and `libproc_macro_internal` token streams, enabling procedural macro interoperability in both directions.

## Important APIs/data structures
- Static suffix bimap `BiMap<PrimitiveCoreType, std::string> suffixes` maps numeric literal type hints to Rust suffix strings like `u8`, `i64`, `f32`, and `usize`.
- Forward conversion APIs:
  - `ProcMacro::TokenStream convert(const std::vector<const_TokenPtr> &tokens);`
  - `ProcMacro::Literal convert_literal(const_TokenPtr lit);`
- Reverse conversion API:
  - `std::vector<const_TokenPtr> convert(const ProcMacro::TokenStream &ts);`
- Helper functions:
  - `pop_group`
  - location/span converters
  - `handle_suffix`
  - `from_ident`
  - `from_literal`
  - `from_punct`
  - `from_group`
  - `from_tokentree`
  - `from_tokenstream`

## Control flow
- Token-to-proc-macro conversion walks the input token vector and dispatches on `token->get_id()`:
  - literals become `ProcMacro::Literal`
  - identifiers and keywords become `ProcMacro::Ident`
  - multi-character punctuators are split into chains of `ProcMacro::Punct` with `JOINT` spacing except for the last `ALONE` punct
  - single punctuators become one `ALONE` punct
  - left delimiters push a new nested `TokenStream` frame
  - right delimiters pop the frame via `pop_group`, wrap it as a `ProcMacro::Group`, and append it to the parent stream.
- Literal conversion preserves source text and numeric suffixes by using the token’s `type_hint`.
- Reverse conversion recursively walks `TokenStream` trees:
  - idents are re-lexed from their string spelling
  - literals are converted through `Token::make_*` factories according to proc-macro literal kind
  - punct chains accumulate Unicode code points until an `ALONE` punct ends the chain, then the whole chain is re-lexed into a frontend token
  - groups emit matching delimiter tokens around recursively converted nested contents.

## Dependencies
- Includes `rust-lex.h`, `rust-token-converter.h`, `bi-map.h`, `line-map.h`, and `rust-system.h`.
- Depends on frontend token APIs (`Token`, `TokenId`, `PrimitiveCoreType`, `const_TokenPtr`) and `libproc_macro_internal/proc_macro.h`.
- Uses the frontend lexer as a reconstruction tool when converting proc-macro idents and punct chains back into native tokens.

## Integration points
- This file is the adapter layer between gccrs’s lexer/token model and the proc-macro ABI representation consumed by procedural macro infrastructure.
- Group and span handling make it central to macro expansion correctness.
- Numeric suffix preservation matters for literal semantics after a round-trip through procedural macros.

## Risks
- The forward conversion switch is large and must stay synchronized with the token enum; unsupported token kinds fall into `rust_unreachable()`.
- Reverse conversion re-lexes strings and punctuator chains, so any mismatch between proc-macro spelling conventions and the lexer can change tokens on round-trip.
- Raw string kinds `STR_RAW` and `BYTE_STR_RAW` are explicitly unhandled in `from_literal`, which is a known semantic gap.
- Delimiter balancing is assumed; malformed proc-macro token streams could produce unexpected behavior if not validated earlier.

## Test/build signals
- No selftests appear in this file.
- The use of `rust_unreachable()` in unsupported branches means missing token coverage will fail hard during exercised macro paths rather than degrade silently.
