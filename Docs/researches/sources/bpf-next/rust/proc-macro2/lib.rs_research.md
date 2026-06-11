# Research: sources/bpf-next/rust/proc-macro2/lib.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/lib.rs`
- Purpose: public facade for `proc-macro2`, defining `TokenStream`, `Span`, `TokenTree`, `Group`, `Punct`, `Ident`, `Literal`, `LexError`, and `token_stream::IntoIter`; configuration is heavily `cfg`-gated (`feature = "proc-macro"`, `wrap_proc_macro`, `span_locations`, `procmacro2_semver_exempt`, `super_unstable`) and selects either `fallback` or `wrapper` as `imp`.
- Integration: depends on internal modules `marker`, `parse`, `probe`, `rcvec`, optional `location`, plus `proc_macro`/`std`; acts as the stable API layer above compiler-backed or fallback implementations, preserving hygiene/span behavior across both paths.
- Risks / study notes: many APIs panic or degrade under specific runtimes/toolchains (`Span::unwrap`, literal constructors, unstable span/location methods, negative literal round-tripping, `Delimiter::None` caveats); read this file as API contract and feature matrix, then trace concrete behavior in `wrapper.rs` and `fallback`/`parse.rs`.
