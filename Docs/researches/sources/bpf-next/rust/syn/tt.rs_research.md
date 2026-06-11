# Research: sources/bpf-next/rust/syn/tt.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/tt.rs`
- Provides `TokenTreeHelper<'a>` and `TokenStreamHelper<'a>` for structural `PartialEq`/`Hash` over `proc_macro2` token trees/streams.
- Equality compares groups by delimiter and recursively by contents, punctuation by char plus `Spacing`, literals by `to_string()`, and idents directly; spans are ignored.
- Hashing mirrors the same structure, including explicit delimiter tags and a terminator byte for groups; `TokenStreamHelper` clones streams into `Vec<TokenTree>` before comparing/hashing.
- Integration role is canonicalized token comparison independent of span identity.
- Risks/study notes: literal equality via `to_string()` is textual, not semantic; token-stream helpers allocate/clones eagerly; behavior intentionally treats only visible token structure as significant.
