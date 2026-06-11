# Research: sources/binutils-gdb/gdbserver/ax.cc

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdbserver/ax.cc`
- Purpose: implements gdbserver agent-expression parsing, optional bytecode-to-native compilation, native-emit glue, a format-string-safe-ish `printf` helper, and the bytecode interpreter used for tracepoints/agent evaluation.
- Important symbols: `gdb_agent_op` enum and names from `gdbsupport/ax.def`; packet helpers `gdb_parse_agent_expr`, `gdb_free_agent_expr`, `gdb_unparse_agent_expr`; compiler path `compile_bytecodes`, `bytecode_address_table`, peephole goto-combine logic; interpreter `gdb_eval_agent_expr`; helper `ax_printf`.
- Dependencies: `ax.h`, tracepoint/TSV helpers, `gdbsupport/rsp-low.h`, target-specific `emit_ops`, register collection helpers, inferior-memory access functions, and `format_pieces`.
- Integration role: core execution engine for agent expressions in gdbserver and the in-process agent, both interpreted and target-JIT-like compiled forms.
- Risks: `ax_vdebug` uses `vsprintf` into a fixed 1 KB buffer; compiler handles only a subset of opcodes and returns `expr_eval_unhandled_opcode` for many valid ones; evaluator uses a fixed `STACK_MAX` 100 and relies on bytecode correctness for `pc` bounds; malformed `printf` bytecode can hard-error.
- Study notes: there are two execution models in one file. The non-`IN_PROCESS_AGENT` section is a target-emitter frontend; `gdb_eval_agent_expr` is the portable interpreter and the best place to understand bytecode semantics first.
