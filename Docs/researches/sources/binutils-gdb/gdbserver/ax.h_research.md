# Research: sources/binutils-gdb/gdbserver/ax.h

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdbserver/ax.h`
- Purpose: declarations and shared data structures for agent expressions.
- Important symbols: `enum eval_result_type` generated from `ax-result-types.def`; `struct agent_expr`; `struct eval_agent_expr_context`; function declarations for parse/free/unparse/compile/eval; `struct emit_ops` target callback vtable.
- Dependencies: `regcache.h`, and under `IN_PROCESS_AGENT` the agent support header plus `debug_threads` remapping.
- Integration role: interface between bytecode consumers, interpreter/compiler code, and target-specific native emitters.
- Risks: `emit_ops` is broad and partly optional, so targets can fail late at compile time; `emit_call` is declared here but not used in the visible compiler path, suggesting legacy or target-specific surface area.
