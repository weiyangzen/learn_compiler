# Research: sources/bpf-next/rust/syn/spanned.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/spanned.rs`
- Defines public trait `Spanned` for obtaining a `proc_macro2::Span` covering a syntax-tree node, with a blanket impl for anything implementing `quote::spanned::Spanned`.
- Sealed internally so the trait surface stays controlled; `crate::QSelf` is explicitly included under `full|derive`.
- Most behavior is delegated to quote’s hidden `__span()` machinery rather than implemented here directly.
- Integration role is diagnostics: downstream macros can anchor generated code or errors to AST nodes.
- Study note: docs explicitly call out that complete joined spans depend on nightly `proc_macro::Span::join`; on stable, span quality may collapse to first-token coverage.
