# Research: sources/bpf-next/rust/syn/parse_quote.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/parse_quote.rs`
- Provides `parse_quote!` and `parse_quote_spanned!`, which combine `quote!`/`quote_spanned!` with parsing and panic on invalid generated syntax.
- Defines hidden `parse<T: ParseQuote>` and the `ParseQuote` trait; blanket impl delegates to `Parse`, then extra impls widen support to types that do not implement `Parse` directly.
- Special-case parsers here include `Attribute`, `Vec<Attribute>`, `Field`, `Pat`, `Box<Pat>`, `Punctuated<T, P>`, `Vec<Stmt>`, and `Vec<Arm>`, gated by `full`/`derive` features.
- Integrates printing and parsing subsystems: macro expansion produces `proc_macro2::TokenStream`, then `Parser::parse2` parses it.
- Risks/study notes: failures panic instead of returning `Result`; `Field` parsing contains ad hoc named-vs-unnamed detection (`Ident` + `:` but not `::`); feature gates materially change supported targets.
