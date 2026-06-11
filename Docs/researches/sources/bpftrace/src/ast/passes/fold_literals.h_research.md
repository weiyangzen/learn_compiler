# Research: sources/bpftrace/src/ast/passes/fold_literals.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/fold_literals.h`
- Purpose: declares literal-folding APIs for both ad hoc expression folding and full-pass execution.
- Important symbols: `fold(ASTContext&, Expression&)`, `fold(ASTContext&)`, `eval_bool(Expression)`, `CreateFoldLiteralsPass()`.
- Dependencies/integration: this header is used both by the pass pipeline and by later passes that synthesize/rewrite expressions and want to re-fold them.
- Risks/study notes: `eval_bool` assumes the input is already a literal-like expression and will `LOG(BUG)` otherwise.
