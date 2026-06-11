# Research: sources/bpf-next/rust/syn/token.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/token.rs`
- Defines Syn’s token model: sealed `Token` trait, low-level token impls (`Punct`, `Literal`, `TokenTree`, `proc_macro2::Group`, `Lifetime`), generated keyword/punctuation/delimiter structs, special `Underscore` and none-delimited `Group`, and the public `Token!` macro.
- Heavy macro generation (`define_keywords!`, `define_punctuation!`, `define_delimiters!`) creates constructors, defaults, trait impls, parsing, peeking, printing, and span storage conventions. Punctuation structs store one span per character; single-span tokens deref to `WithSpan`.
- Hidden parsing helpers implement exact keyword/punctuation matching using `ParseStream::step` and `Cursor`, respecting joint punctuation spacing for multi-char operators. Hidden printing helpers rebuild `TokenStream` with preserved spans.
- Integration role is foundational: nearly every parser/printer in this subset depends on these token types and `Token!` expansion.
- Risks/study notes: multi-char punctuation matching is spacing-sensitive; `Underscore` is special-cased because it may arrive as ident or punct; delimiter tokens are not parsed via `Parse` here but via surrounding macros elsewhere.
