# Research: sources/bpf-next/rust/syn/op.rs

Source group: `group-004176-14ada6b995c3`
Grouped report: `Docs/researches/groups/group-004176-14ada6b995c3_research.md`

## `sources/bpf-next/rust/syn/op.rs`
- Purpose: defines AST enums for Rust unary and binary operators, with straightforward parse and print support.
- Important symbols: `BinOp` covers arithmetic, logical, bitwise, comparison, and assignment operators; `UnOp` covers dereference, logical not, and negation. Both enums are `#[non_exhaustive]`.
- Parsing behavior: `Parse for BinOp` checks longer/more specific tokens before shorter ones (`+=` before `+`, `<<=` before `<<`, etc.), which is necessary for correct token classification; `UnOp` uses `lookahead1` for error quality.
- Printing behavior: `ToTokens` simply forwards the stored token for each variant.
- Dependencies: uses token wrapper types from `token`, parse traits from `parse`, `quote` for printing, and `lookahead` indirectly through `ParseStream::lookahead1`.
- Integration role: reused throughout expression/type parsing and transformation APIs as the canonical operator representation exported from `lib.rs`.
- Risks: downstream exhaustive matches must keep fallback arms because the enums are non-exhaustive; semantics such as precedence/associativity are not encoded here, only token identity.
- Study notes: this file is intentionally minimal; operator precedence and expression grammar live elsewhere, so treat these enums as leaf syntax tokens rather than semantic operator logic.
