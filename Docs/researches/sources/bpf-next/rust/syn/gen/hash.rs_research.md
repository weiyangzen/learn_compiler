# Research: sources/bpf-next/rust/syn/gen/hash.rs

Source group: `group-004174-9a9a1ed470ac`
Grouped report: `Docs/researches/groups/group-004174-9a9a1ed470ac_research.md`

## `sources/bpf-next/rust/syn/gen/hash.rs`
Generated `syn` support code implementing `std::hash::Hash` across a large slice of the AST when `extra-traits` is enabled. It exists to make parsed syntax nodes usable in `HashMap`/`HashSet`-style consumers without hand-maintained per-node hashing.

- Feature/config gating is central: most impls require `derive` and/or `full`, and docs are annotated with `doc(cfg(feature = "extra-traits"))`. This file only participates for those feature combinations.
- Important symbols: `impl Hash for crate::*` on many AST enums/structs; `TokenStreamHelper` is used for token-stream-backed `Verbatim` cases and macro/meta bodies; `std::hash::{Hash, Hasher}` is the only external std dependency.
- Hash strategy is structural, not textual: structs hash selected fields in order, enums hash a fixed `u8` discriminant plus payload, and some zero-information nodes hash nothing (`TypeInfer`, `TypeNever`, `UseGlob`). Uninhabited `ImplRestriction` uses `match *self {}`.
- Integration role: this is part of `syn`’s generated trait surface, mirroring AST definitions so downstream procedural macro tooling can compare/cache AST fragments by hash without writing custom wrappers.
- Notable semantics visible here: many punctuation/token wrapper fields are included when they materially distinguish syntax (`colon2_token`, `where_clause`, `mutability`, etc.), while `Verbatim` nodes rely on token helper hashing and `Lit::Verbatim` hashes `to_string()`, implying a token-text-based fallback rather than richer structured hashing.
- Risks/study notes: manual edits are unsafe because generation will overwrite them; correctness depends on staying exactly in sync with AST variant sets and feature gates; enum discriminant numbering is an internal compatibility point for behavior within a build; `Verbatim`/token-stream hashing may be less semantically stable than typed nodes if token formatting or helper behavior changes.
