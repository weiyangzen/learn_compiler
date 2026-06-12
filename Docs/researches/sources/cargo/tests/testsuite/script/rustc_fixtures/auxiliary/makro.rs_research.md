# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/auxiliary/makro.rs

## Purpose
This proc-macro crate is an observer fixture used to prove that proc-macro token parsing should not reinterpret frontmatter-looking text as Cargo/rustc frontmatter.

## Important APIs/Data Structures
- `#[proc_macro] pub fn check(_: TokenStream) -> TokenStream`.
- Uses `proc_macro::{Literal, TokenStream}`.
- Explicit parses of `"---"` and `"---\n---"` into token streams and literals.

## Control Flow
`check` ignores its input, then executes a series of assertions about how `"---"` lexes under proc-macro parsing. It expects one parse to fail, another to yield six punctuation tokens, and literal parsing to fail. It returns `Default::default()` so the calling fixture compiles without generated code.

## Dependencies
- Rust `proc_macro` API.
- Referenced by `location-proc-macro-observer.rs` through `//@ proc-macro: makro.rs`.

## Integration Points
- Couples Rust parser behavior to Cargo’s script frontmatter tests by demonstrating that frontmatter-like syntax remains ordinary token data in proc-macro contexts.

## Risks
- Sensitive to upstream parser or proc-macro tokenization changes.
- Because the assertions are runtime checks inside macro execution, failures may appear as proc-macro panics rather than normal parse diagnostics.

## Test/Build Signals
- Parent fixture is `//@ check-pass`.
- Inline comments reference upstream rust issues, making this file a regression lock for known parser edge cases.
