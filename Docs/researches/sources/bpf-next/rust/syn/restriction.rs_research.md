# Research: sources/bpf-next/rust/syn/restriction.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/restriction.rs`
- Defines visibility-related AST: `Visibility` (`Public`, `Restricted`, `Inherited`), `VisRestricted`, and placeholder `FieldMutability`.
- Parsing recognizes plain `pub`, restricted `pub(self|super|crate)`, `pub(in path)`, and a special empty none-delimited group emitted by macro `$:vis` matchers to mean inherited visibility.
- Uses speculative parsing (`parse::discouraged::Speculative`) to disambiguate `pub(...)` visibility from tuple-type syntax, especially by requiring the inner restricted form to fully consume the parenthesized content.
- Printing emits restricted visibilities with `PathStyle::Mod`, intentionally suppressing path arguments.
- Risks/study notes: this parser is defensive around ambiguity (`pub (crate::A, crate::B)` should not become restricted visibility); `FieldMutability` is reserved scaffolding and currently non-functional.
