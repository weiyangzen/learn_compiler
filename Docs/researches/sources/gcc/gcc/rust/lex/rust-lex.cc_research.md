# Research: sources/gcc/gcc/rust/lex/rust-lex.cc

## Purpose
This file implements the Rust frontend lexer: Unicode-aware character classification, file/string-backed tokenization, line-map tracking, literal parsing, comment/doc-comment handling, escape decoding, token post-processing, and the local selftests for input decoding.

## Important APIs/data structures
- Low-level helpers include `operator+=(std::string&, Codepoint)`, `Codepoint::as_string()`, and classifiers such as `is_whitespace`, `is_identifier_start`, `is_identifier_continue`, `is_x_digit`, `is_octal_digit`, `is_bin_digit`, and `check_valid_float_dot_end`.
- `Lexer` constructors wire `RAIIFile`, `InputSource`, `buffered_queue`, and line-map state.
- `classify_keyword()` consults `Rust::Values::Keywords::keywords_tokens` and gates edition-specific reserved words such as `try`.
- `build_token()` is the main state machine. It handles shebang stripping, whitespace/newline bookkeeping, punctuation/operator tokens, comments and doc comments, identifiers/keywords, raw identifiers, byte/string/raw string literals, integer/float literals, chars, and lifetimes.
- Parsing helpers cover number suffixes, decimal and exponent fragments, `\x` and `\u{...}` escapes, string continuations, raw strings, raw byte strings, byte chars, and parser-facing token splitting.
- Selftests under `CHECKING_P` validate `InputSource` decoding behavior.

## Control flow
- Tokenization is lazy: parser requests trigger `build_token()` through `token_queue`.
- `build_token()` loops until it either emits a token or consumes ignorable input. It updates `current_line`/`current_column` continuously and calls `start_line()` whenever a logical new line begins.
- Comments are fully consumed in the lexer. Ordinary comments are dropped, while line/block doc comments are converted into `INNER_DOC_COMMENT` or `OUTER_DOC_COMMENT` tokens with normalized text payload.
- Literal parsing fans out by prefix or current character:
  - `b'...'`, `b"..."`, and `br#"... "#` use byte-specific routines.
  - `r#ident` and `r###"..."###` use raw-identifier/raw-string parsing.
  - Decimal and non-decimal numeric literals are parsed with suffix handling and non-decimal values are converted to decimal strings using GMP `mpz_t`.
  - `'x'` vs `'lifetime` is disambiguated in `parse_char_or_lifetime()`.
- Error handling generally emits diagnostics and either returns `nullptr`, produces an EOF token, or keeps scanning after adjusting internal state.

## Dependencies
- Includes `rust-codepoint.h`, `rust-lex.h`, diagnostics, line-map support, edition handling, `safe-ctype.h`, `cpplib.h` for Unicode XID checks, and `rust-keyword-values.h`.
- Depends on token factories from `rust-token.h`, input decoding from `rust-input-source.h`, and GMP integer conversion routines.

## Integration points
- The parser is the primary consumer via token peek/skip/split operations.
- GCC location machinery is integrated through `Linemap` and `linemap_position_for_column`/`linemap_line_start`.
- Edition configuration changes keyword classification behavior.
- Diagnostic quality across the frontend depends on this file’s location tracking and specific lexer error messages.

## Risks
- The lexer is large and highly stateful; line/column maintenance errors can create misleading diagnostics far from the real bug.
- There are explicit implementation caveats, including a FIXME that `parse_utf8_escape` does not update `current_char` correctly and a deprecated `replace_current_token()` path.
- Numeric literal parsing accepts separators and then normalizes values; parser/codegen code must rely on token payloads rather than original textual spelling for non-decimal ints.
- Raw string, nested comment, and shebang handling each contain nontrivial lookahead logic, so off-by-one mistakes are plausible maintenance hazards.

## Test/build signals
- This file contains direct selftests for `InputSource` under `CHECKING_P`.
- Build-time signals include strong coupling to token IDs, keyword tables, and line-map APIs.
- Runtime signals are broad: any parser regression, wrong `dump-lex` output, bad doc comment tokenization, or inaccurate source locations can usually be traced back here.
