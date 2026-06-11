# Research: sources/binutils-gdb/gdbserver/ax-result-types.def

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdbserver/ax-result-types.def`
- Purpose: X-macro list of agent-expression evaluation result codes and user-visible string descriptions.
- Important symbols: `AX_RESULT_TYPE(expr_eval_..., "terror:...")` entries such as `expr_eval_no_error`, `expr_eval_stack_overflow`, `expr_eval_invalid_memory_access`.
- Dependencies: included by `ax.h` for enum generation; likely also reused elsewhere for string tables.
- Integration role: single source of truth for error/result taxonomy in agent-expression evaluation.
- Risks: ordering and names are ABI-like for any generated enums/string mappings; adding/removing entries affects all includers.
