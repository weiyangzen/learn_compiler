# Research: sources/binutils-gdb/gdb/ax-gdb.h

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/ax-gdb.h`
- Purpose: public interface for GDB-to-agent-expression translation plus the static value descriptor used during code generation.
- Important symbols: `enum axs_lvalue_kind`, `struct axs_value`, and exported generators `gen_trace_for_expr`, `gen_trace_for_var`, `gen_trace_for_return_address`, `gen_eval_for_expr`, `require_rvalue`, `gen_printf`.
- Dependencies: `ax.h` for agent-expression types and GDB core forward declarations such as `expression`, `symbol`, `gdbarch`.
- Integration role: this header exposes the translation API to tracepoint/agent-expression consumers while hiding the large implementation details in `ax-gdb.c`.
- Risks/study notes: `axs_value` is the key mental model for the implementation. The header comment explains why bytecode generation must preserve lvalue/rvalue distinctions instead of eagerly fetching values, which is essential for understanding the `.`, `->`, `&`, and assignment handling in the implementation.
