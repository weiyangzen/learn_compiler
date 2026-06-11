# Research: sources/bpf-next/rust/syn/precedence.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/precedence.rs`
- Encodes operator/expression precedence as an internal enum `Precedence`, used primarily by printing code.
- `of_binop` maps `BinOp` variants to precedence classes; `of(&Expr)` classifies expressions when printing is enabled, with special handling for closures, jump expressions, unary/reference/raw-address, and outer attributes.
- Depends on expression AST, `BinOp`, and under `full` feature many concrete `Expr*` node types.
- Integration role is formatting correctness: printers can decide when parentheses are needed based on `PartialOrd` over enum discriminants.
- Risks/study notes: precedence ordering depends on enum declaration order cast to `u8`; changing variant order is behavior-changing. `Expr::Verbatim` is treated as unambiguous, which is pragmatic but coarse.
