# Research: sources/bpf-next/rust/syn/stmt.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/stmt.rs`
- Defines statement/block AST: `Block`, `Stmt`, `Local`, `LocalInit`, `StmtMacro`.
- Parsing logic is heuristic-rich: `Block::parse_within` handles repeated bare semicolons, `parse_stmt` distinguishes local/item/expr/macro using lookahead, and `stmt_local` supports typed patterns plus `let ... else`.
- `stmt_expr` parses an expression, then reattaches outer attributes onto the leftmost legal expression node by walking through assign/binary/cast nesting before deciding semicolon requirements.
- Printing uses expression-specific fixup/classification helpers to preserve precedence and statement semicolon rules.
- Risks/study notes: this is a core ambiguity boundary. Item-vs-expression detection relies on many token predicates; macro statements are split between brace-delimited “statement macro” handling and expression macros; semicolon enforcement depends on external `classify::*` helpers.
