# Research: sources/cargo/crates/cargo-platform/src/error.rs

## Purpose
Defines parse error types and user-facing formatting for invalid Cargo platform and cfg expressions.

## Important APIs/Data Structures
- `ParseError`: stores the original input string plus a `ParseErrorKind`.
- `ParseErrorKind`: non-exhaustive enum covering unterminated strings, unexpected characters or tokens, incomplete expressions, trailing content, and invalid target specifiers.
- `ParseError::new`: convenience constructor used throughout the parser and platform validation code.

## Control Flow
- Parser and validation code build `ParseError` values with `ParseError::new`.
- `Display for ParseError` wraps the specific failure with the original text: `failed to parse ... as a cfg expression`.
- `Display for ParseErrorKind` renders a more targeted explanation depending on the variant.
- `std::error::Error` is implemented to integrate with standard Rust error handling.

## Dependencies
- `std::fmt`

## Integration Points
- Used by [src/cfg.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/cfg.rs) for lexical and syntactic failures.
- Used by [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/lib.rs) for invalid named platform errors.
- Re-exported publicly by the crate root.

## Risks
- The outer message always says “as a cfg expression,” even when validating a named target; this is acceptable but slightly imprecise.
- `ParseErrorKind` is `non_exhaustive`, so downstream exhaustive matches are intentionally prevented.

## Test/Build Signals
- Error-string fragments are asserted in [tests/test_cfg.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/tests/test_cfg.rs), making message wording part of the compatibility surface for tests.
