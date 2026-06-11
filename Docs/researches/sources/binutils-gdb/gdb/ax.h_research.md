# Research: sources/binutils-gdb/gdb/ax.h

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/ax.h`
- Purpose: declares the agent-expression IR, bytecode enum, flaw states, and the API for constructing and inspecting agent bytecode.
- Important symbols: `struct agent_expr` owns the byte buffer, architecture/scope, verifier outputs (`flaw`, stack heights, `max_data_size`), register mask, and tracing flags; `enum agent_op` is generated from `gdbsupport/ax.def`; `agent_expr_up` is the owning pointer type.
- Dependencies: `gdbarch` and core GDB scalar types; opcode values come from `ax.def`.
- Integration role: shared contract between bytecode emitters, validators, printers, and architecture-specific pseudo-register hooks.
- Risks: `reg_mask` may be shorter than the architecture register file by design; callers must not assume full coverage. `trace_string`/`tracing` affect codegen policy but are only state, not self-enforcing.
- Study notes: the comments describe the whole design intent clearly: host-side symbolic expressions are lowered into architecture-neutral, symbol-free bytecode for remote agents.
