# Research: sources/gcc/gcc/rust/lex/rust-input-source.h

## Purpose
This header defines the UTF-8 decoding layer used by the Rust lexer. It abstracts raw byte sources into a pre-decoded stream of `Codepoint` values and handles UTF-8 validation, BOM skipping, and buffering for both file-backed and string-backed lexing.

## Important APIs/data structures
- `InputSource` is the abstract base class. It stores a decoded `std::vector<Codepoint> chars`, the current read position `pos`, and the validity flag `is_valid_utf8`.
- `next_byte()` is the single required virtual hook implemented by concrete subclasses.
- `next_codepoint()` performs UTF-8 decoding for 1-, 2-, 3-, and 4-byte sequences and recognizes the UTF-8 BOM constants `UTF8_BOM1/2/3`.
- `init()` eagerly reads the entire input source, decoding bytes into `chars` until EOF or invalid UTF-8.
- `next()`, `is_valid()`, and `get_chars()` are the public consumption APIs.
- `FileInputSource` implements `next_byte()` via `fgetc(FILE*)`.
- `BufferInputSource` implements `next_byte()` over a `const std::string&` plus offset.

## Control flow
- Concrete constructors call `init()` after their own state is ready because decoding depends on virtual dispatch to `next_byte()`.
- `init()` repeatedly calls `next_codepoint()`, appending valid codepoints into `chars` until EOF or `CODEPOINT_INVALID`.
- `next_codepoint()` branches on the lead byte to determine sequence length, validates continuation bytes, recursively skips a leading UTF-8 BOM, and returns `Codepoint::eof()` at stream end.
- Once initialized, lexing is decoupled from I/O: `next()` simply walks the buffered `chars` vector.

## Dependencies
- Uses `rust-codepoint.h` for `Codepoint`, EOF markers, and invalid-codepoint representation.
- Uses `optional.h` for `tl::optional`.
- Depends on stdio for `FILE*` and `fgetc`, and on `std::vector`/`std::string` from the common system headers transitively.

## Integration points
- `rust-lex.h`/`rust-lex.cc` construct `FileInputSource` and `BufferInputSource` to feed the lexer's `buffered_queue<Codepoint,...>`.
- Selftests in `rust-lex.cc` exercise this layer directly with multilingual and BOM-containing inputs.
- Any lexer validity checks for malformed UTF-8 rely on `InputSource::is_valid()`.

## Risks
- Decoding is eager and whole-input buffered, which simplifies lexing but can increase memory use for very large source files.
- Invalid UTF-8 stops buffering at the first bad sequence and leaves already-read codepoints intact; downstream code must check `is_valid()` rather than assuming partial buffers are safe.
- Overlong encodings and some Unicode semantic validity checks are not visibly rejected here; the implementation mainly checks continuation-byte shape.

## Test/build signals
- `rust_input_source_test()` in `rust-lex.cc` is the clearest direct signal. It covers ASCII, BOM stripping, Cyrillic, emoji/ZWJ sequences, and Japanese text through both buffer and file sources.
- Compile-time coupling is straightforward: failures would come from `Codepoint` or `optional` interface changes.
