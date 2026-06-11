# Research: sources/bpftrace/src/ast/passes/loop_return.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/loop_return.cpp`
- Purpose: rewrites `return` inside `for`/`while` bodies into loop-safe control flow by storing an optional return value in synthetic variables, then breaking outward until a non-loop context can emit the real `return`.
- Important symbols: `LoopReturn`, `loop_depth_`, `loop_return_`, `get_return_var()` -> `__return_value`, `get_return_set_var()` -> `__return_value_set`, and `inject()` which prepends declarations/initialization into `Probe`/`Subprog` blocks.
- Dependencies/integration: uses AST node builders from `ASTContext`, `Visitor`, and `Jump`/`BlockExpr`/`IfExpr` nodes; scheduled in parse passes before control-flow analysis, so later passes see normalized loop exits.
- Risks/study notes: mixed `return`/`return value` usage inside one loop is rejected as inconsistent; nested loops are handled by repeated `break` injection; reserved temp names are hard-coded and rely on compiler-internal naming discipline; comments explain a verifier-driven workaround where `__return_value_set` must be an integer, not a boolean.
