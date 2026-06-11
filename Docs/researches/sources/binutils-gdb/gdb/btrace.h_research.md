# Research: sources/binutils-gdb/gdb/btrace.h

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/btrace.h`
- Purpose: Public data structures and APIs for GDB’s per-thread branch tracing subsystem.
- Important symbols/configuration:
  - `btrace_insn_class`, `btrace_insn_flag`, `btrace_insn`.
  - `btrace_function_flag`, `btrace_function`, modeling decoded function segments, gaps, pseudo-call-stack links, and normalized nesting level.
  - Iterator/state types: `btrace_insn_iterator`, `btrace_call_iterator`, `btrace_insn_history`, `btrace_call_history`.
  - Thread-wide state in `btrace_thread_info`: target handle, raw data, decoded functions, aux data, ptwrite callback/context, gap count, replay position, stop reason, maintenance data.
  - Optional PT packet struct `btrace_pt_packet` and maintenance-union types.
  - Public lifecycle and iterator APIs: `btrace_enable/fetch/clear/...`, `btrace_insn_*`, `btrace_call_*`, history setters, replay/empty queries.
- Dependencies:
  - Relies on `gdbsupport/btrace-common.h` for raw trace/config types, `waitstatus.h`, enum flag helpers, and optionally `intel-pt.h`.
- Integration role:
  - Defines the contract shared by target backends, the record/replay UI, maintenance commands, and architecture-specific PT extensions.
- Risks:
  - `btrace_thread_info` mixes ownership of raw data, decoded data, callbacks, history caches, and maintenance state; cleanup order matters.
  - Gap semantics are encoded structurally as empty `btrace_function` segments, so callers must not assume every function has instructions.
- Study notes:
  - The comments on `prev`/`next`/`up` in `btrace_function` are essential for understanding how a linear execution trace is turned into a reconstructable call history.
