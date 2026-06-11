# Research: sources/bpf-next/rust/syn/pat.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/pat.rs`
- Defines the pattern AST: `Pat` plus structs like `PatIdent`, `PatOr`, `PatParen`, `PatReference`, `PatRest`, `PatSlice`, `PatStruct`, `PatTuple`, `PatTupleStruct`, `PatType`, `PatWild`, and `FieldPat`.
- Reuses expression AST variants for several pattern forms via type aliases (`PatConst`, `PatLit`, `PatMacro`, `PatPath`, `PatRange`), showing tight coupling between pattern and expression representation.
- Parsing module implements `Pat::parse_single`, `parse_multi`, and `parse_multi_with_leading_vert`, then a large set of helpers for ambiguous forms: path/macro/struct/range disambiguation, tuple-vs-paren, field shorthand, slice restrictions, and const-block verbatim capture.
- Printing module reconstructs patterns with `ToTokens`, including normalization details like injecting a comma for one-element tuple patterns and inserting a comma before `..` in struct patterns when needed.
- Risks/study notes: this file is ambiguity-heavy; unsupported/legacy syntax is sometimes preserved as `Pat::Verbatim`; `box` patterns are token-preserved rather than strongly typed here; slice parsing explicitly rejects unparenthesized open-ended range patterns.
