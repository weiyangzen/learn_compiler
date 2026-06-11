# Research: sources/bpftrace/src/ast/passes/fold_literals.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/fold_literals.cpp`
- Purpose: constant-folding and compile-time simplification for AST expressions, including positional params, `comptime`, tuple/record comparisons, and some builtin/call special cases.
- Important symbols: `LiteralFolder` returns `std::optional<Expression>` replacements; `eval_binop()` performs overflow-aware arithmetic on `uint64_t`/`int64_t`; `compare_literal_exprs()` handles tuples/records recursively; `fold()` overloads expose whole-AST or single-expression folding.
- Dependencies/integration: depends on AST construction via `ASTContext`, optional `BPFtrace` access for positional parameters and `__builtin_usermode`, and runs as an AST-rewriting pass before later typing/codegen.
- Risks/study notes: the pass is intentionally conservative and leaves non-hermetic expressions alone. There are suspicious boolean/string folds: for string `LAND`/`LOR`, the code checks `rs->value.empty()` where normal truthiness would usually be `!empty()`, which looks worth auditing. Folding also attaches overflow diagnostics (`FLOW_ERROR`) early, so later passes may see already-partially-simplified trees with errors.
