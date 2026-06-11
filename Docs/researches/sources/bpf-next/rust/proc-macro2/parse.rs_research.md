# Research: sources/bpf-next/rust/proc-macro2/parse.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/parse.rs`
- Purpose: fallback lexer/parser from source text to `fallback::TokenStream`, with `Cursor`, whitespace/comment skipping, delimiter stack handling, doc-comment desugaring to `#[doc = ...]`, and token parsers for identifiers, punct, literals, strings, chars, ints, floats, and lifetimes.
- Integration: depends on fallback token types/builders plus public `Delimiter`/`Punct`/`Spacing`/`TokenTree`; feeds `TokenStream::from_str` behavior when compiler APIs are unavailable or intentionally bypassed.
- Risks / study notes: many syntax edge cases are manually encoded here (nested block comments, raw string delimiters, escaped newlines, suffix parsing, `'` lifetime disambiguation, special `(/*ERROR*/)` token); this is the main place to study correctness drift against rustc.
