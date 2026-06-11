# Research: sources/bpf-next/rust/syn/fixup.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/fixup.rs`
- Purpose: printer-side context engine that decides when expressions need parentheses or precedence adjustments so emitted tokens reparse to the same AST in statement, condition, and match-arm contexts.
- Important symbols: `FixupContext` with constructors `NONE`, `new_stmt`, `new_match_arm`, `new_condition`; transformation helpers `leftmost_subexpression_with_operator`, `leftmost_subexpression_with_dot`, `rightmost_subexpression[_fixup]`, `parenthesize`, and `precedence`. Under `full`, `scan_left`/`scan_right` implement deeper ambiguity analysis.
- Dependencies/configuration: depends on `classify`, `Expr`, `Precedence`, and several `Expr*`/`ReturnType` variants under `full`.
- Integration role: tightly coupled to `expr.rs` printing; it supplies the policy layer that turns AST precedence plus Rust statement/condition quirks into correct token output.
- Risks: this is subtle grammar-correction logic rather than simple precedence handling. Bugs here would surface as code that prints fine but reparses differently, especially around jumps (`break`/`return`/`yield`), ranges, closures, struct literals in conditions, and braced expressions/macros at statement boundaries.
- Study notes: many flags exist solely for leftmost/rightmost subexpression boundary cases. The file’s comments are essential to understanding why apparently redundant booleans are separate.
