# Research: sources/binutils-gdb/gdb/ax-general.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/ax-general.c`
- Purpose: builds, disassembles, and validates GDB “agent expressions”, a bytecode stream meant to run on remote tracing agents rather than in host-side expression evaluators.
- Important symbols: `append_const`/`read_const` encode big-endian immediates; `ax_const_l`, `ax_reg`, `ax_tsv`, `ax_string`, `ax_goto`/`ax_label` are the main bytecode emitters; `aop_map` plus `ax_print` decode opcodes using `gdbsupport/ax.def`; `ax_reqs` computes stack heights, jump validity, register mask use, and `agent_flaw_*`.
- Dependencies: `ax.h` for `agent_expr` and opcode enum, `gdbarch` hooks for register mapping and pseudo-register support, GDB diagnostics/UI helpers for printing and errors.
- Integration role: this is the implementation behind tracepoint/agent bytecode generation and sanity checking; `ax_reqs` is effectively the verifier for bytecode structural correctness.
- Risks: `ax_pick` calls `append_const (x, 1, depth)`, which appears argument-swapped relative to the helper signature and would emit malformed operands; `ax_label` patches without explicit bounds checking on `patch`; floating-point constants are explicitly unsupported.
- Study notes: `ax_reqs` is the best entry point for understanding the bytecode model because it encodes stack discipline, branch rules, and register tracking in one pass.
