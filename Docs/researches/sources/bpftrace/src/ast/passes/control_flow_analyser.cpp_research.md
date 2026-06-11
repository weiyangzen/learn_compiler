# Research: sources/bpftrace/src/ast/passes/control_flow_analyser.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/control_flow_analyser.cpp`
- Purpose: validates control-flow legality, injects implicit terminators, and rewrites unreachable code so later passes still see it for typing/inference.
- Important symbols: `JumpDisallowed<...>` bans `break`/`continue`/`return` in specific scopes; `ControlFlowAnalyser<Ts...>` answers whether a subtree definitely terminates for a given jump set; `inject_jump()` appends synthetic jumps or wraps expressions into block expressions; `ExitReturn` rewrites `exit(...)` into `exit; return`.
- Dependencies/integration: operates directly on AST nodes and produces the sentinel `ControlFlowChecked` state used by codegen. It is a normalization pass: probes/subprogs get implicit `return`, loops get implicit `continue`/`break` structure, unreachable statements become an `if (true) ... else dead_code` form.
- Risks/study notes: the pass mutates AST shape aggressively, so later analyses must tolerate synthetic `IfExpr`/`BlockExpr` nodes and dead-code branches. There is a likely typo `viist(Range &range)` which means the intended specialized overload is not actually registered under `visit`; that is worth checking in the base visitor behavior.
