# Research: sources/bpf-next/rust/syn/path.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/path.rs`
- Defines the path/generic-argument AST: `Path`, `PathSegment`, `PathArguments`, `GenericArgument`, `AngleBracketedGenericArguments`, `AssocType`, `AssocConst`, `Constraint`, `ParenthesizedGenericArguments`, and `QSelf`.
- Key helpers on `Path` are `is_ident`, `get_ident`, and `require_ident`, which encode the exact “single bare identifier” rule including absence of generics and leading `::`.
- Parsing handles standard paths, mod-style paths without generics, qualified paths (`qpath`), turbofish, and generic-argument disambiguation between type args, const args, associated type bindings, associated const bindings, and constraints.
- Printing module reconstructs paths and generic args, with notable behavior: angle-bracketed args are printed with lifetimes before non-lifetimes regardless of original order, and `PathStyle` controls whether turbofish/args are emitted.
- Risks/study notes: `expr_style` changes whether `<...>` is parsed as path arguments; `parse_mod_style` is intentionally stricter than ordinary path parsing; `QSelf.position` is structural and crucial for correct pretty-printing.
