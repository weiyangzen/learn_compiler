# Research: sources/gcc/gcc/rust/lex/rust-lex.h

## Purpose
This header declares the Rust lexer and its file wrapper utilities. It exposes the tokenization API used by the parser, plus the internal helper surface for location tracking, token splitting, escape parsing, numeric literal parsing, and raw/string/identifier handling.

## Important APIs/data structures
- `RAIIFile` wraps `FILE*` ownership, stdin handling, filename tracking, and file-type validation via `fstat`.
- `Lexer` is the main class. Public entry points are the file/string constructors, `input_source_is_valid_utf8()`, token peeking/skipping, `build_token()`, `replace_current_token()`, `split_current_token(...)`, and accessors for the line map and filename.
- Internal helpers include character queue access (`peek_input`, `skip_input`), location management (`get_current_location`, `start_line`), keyword classification, numeric parsing, string/escape parsing, and token constructors for the different literal families.
- `Lexer` stores `RAIIFile input`, line/column counters, current `Codepoint`, a `Linemap*`, optional token-dump output, `std::unique_ptr<InputSource> raw_input_source`, a `buffered_queue<Codepoint,...> input_queue`, and a lazily producing `buffered_queue<TokenPtr,...> token_queue`.
- Nested `TokenSource` adapts the lexer to the token queue by calling `build_token()` on demand.

## Control flow
- Construction chooses either `FileInputSource` or `BufferInputSource`, initializes line tracking, and wires both buffered queues.
- Parser-facing token access is demand-driven: `peek_token()` asks `token_queue` for future tokens, which in turn calls `build_token()` as needed.
- `skip_token()` either consumes the queue directly or routes through `dump_and_skip()` if lexical dumping is enabled.
- Token correction hooks exist for parser recovery and nested-generic handling: `replace_current_token()` swaps the current token, while `split_current_token()` turns one punctuation token into two or more queued tokens.

## Dependencies
- Includes `rust-linemap.h`, `rust-buffered-queue.h`, `rust-token.h`, `optional.h`, `selftest.h`, and `rust-input-source.h`.
- Relies on GCC line-map APIs, Rust token definitions, and the input decoding layer.

## Integration points
- The parser consumes `Lexer` via token peek/skip and occasionally token splitting for constructs like `>>` in nested generics.
- Diagnostics and tooling use `Linemap`/location access from the lexer to anchor messages.
- Selftests named in this header are implemented under `CHECKING_P` in `rust-lex.cc`.

## Risks
- The header exposes a wide private helper surface, which means changes to tokenization behavior tend to stay concentrated in one implementation file but also make the class large and stateful.
- `replace_current_token()` is marked deprecated in the implementation, so code depending on it may be fragile.
- `get_filename()` assumes the underlying `RAIIFile` has a filename; string-based lexers construct an error sentinel file wrapper instead.

## Test/build signals
- Compile-time signal is high because many parser and lexer call sites depend on this interface.
- Runtime validation comes from parser behavior, `dump-lex` output, and the `rust_input_source_test()` selftest declaration guarded by `CHECKING_P`.
