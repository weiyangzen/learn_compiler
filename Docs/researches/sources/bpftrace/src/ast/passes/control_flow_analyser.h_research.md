# Research: sources/bpftrace/src/ast/passes/control_flow_analyser.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/control_flow_analyser.h`
- Purpose: declares the control-flow normalization pass and its completion marker state.
- Important symbols: `ControlFlowChecked` is an empty state tag indicating the AST has been normalized for control flow; `CreateControlFlowPass()` constructs the pass.
- Dependencies/integration: later passes, notably codegen, can require this state instead of re-checking control flow themselves.
- Risks/study notes: the header encodes the pass contract more than logic; the important detail is that control-flow fixes are in-place AST edits, not a separate IR.
