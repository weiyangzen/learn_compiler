# Research: sources/cargo/crates/cargo-platform/src/cfg.rs

## Purpose
Implements the parser, formatter, matcher, and tokenization logic for Cargo’s internal representation of `cfg` values and `cfg` expressions.

## Important APIs/Data Structures
- `CfgExpr`: enum for `Not`, `All`, `Any`, `Value`, `True`, and `False`.
- `Cfg`: enum for bare names (`unix`) and key/value pairs (`target_os = "linux"`).
- `Ident`: identifier wrapper that preserves whether the source used a raw identifier while intentionally ignoring `raw` in hashing/equality.
- `Tokenizer<'a>`: streaming lexer over the original string.
- `Parser<'a>`: recursive-descent parser built on top of `Tokenizer`.
- `KEYWORDS`: currently `["true", "false"]`, used by higher-level warning logic.

## Control Flow
- `FromStr for Cfg` constructs a `Parser`, parses a single cfg atom with `cfg()`, then rejects trailing content via `rest()`.
- `FromStr for CfgExpr` constructs a `Parser`, parses with `expr()`, then similarly rejects trailing content.
- `Parser::expr` distinguishes `all(...)`, `any(...)`, `not(...)`, bare cfg atoms, and boolean keywords.
- `Parser::cfg` reads an identifier and optionally a `=` plus quoted string to produce `Cfg::Name` or `Cfg::KeyPair`.
- `Tokenizer::next` skips spaces, emits punctuation tokens, lexes raw identifiers (`r#foo`), lexes quoted strings, and raises `ParseError` on unexpected characters or unterminated strings.
- `CfgExpr::matches` recursively evaluates expressions against a slice of `Cfg`, while `matches_key` handles `cfg(...)` wrapper stripping and parse failure fallback.
- `Display` impls serialize the AST back into canonical syntax.

## Dependencies
- `crate::error::{ParseError, ParseErrorKind}`
- `std::fmt`, `std::hash`, `std::iter`, `std::str::FromStr`

## Integration Points
- Re-exported publicly by [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/lib.rs).
- Consumed by the example and tests in the same crate.
- `KEYWORDS` is used by `Platform::check_cfg_keywords` to emit future-incompatibility warnings.

## Risks
- The tokenizer only skips literal spaces, not all Unicode or tab whitespace; tests intentionally show tabs fail.
- Equality ignoring `Ident::raw` is useful for semantic matching, but it means display fidelity and semantic identity diverge.
- The parser accepts Cargo’s current subset of cfg syntax, not the full Rust grammar.

## Test/Build Signals
- [tests/test_cfg.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/tests/test_cfg.rs) exercises valid syntax, invalid syntax, matching semantics, raw identifier handling, and warning-producing cases.
- The file has no external build-time hooks; confidence comes primarily from exhaustive unit tests.
