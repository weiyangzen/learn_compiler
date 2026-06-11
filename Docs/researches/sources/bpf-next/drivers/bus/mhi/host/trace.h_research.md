# Research: sources/bpf-next/drivers/bus/mhi/host/trace.h

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/trace.h`
- Purpose: tracepoint definitions for the MHI host subsystem, exposing transfer generation, interrupt-observed state, PM transitions, event-ring contents, and channel-command transitions to ftrace/perf tooling.
- Important symbols: `TRACE_DEFINE_ENUM` blocks export MHI state/PM/EE/channel-transition enums so trace output is symbolic. Events include `mhi_gen_tre`, `mhi_intvec_states`, `mhi_tryset_pm_state`, `mhi_data_event`, `mhi_ctrl_event`, `mhi_channel_command_start/end`, and `mhi_pm_st_transition`.
- Dependencies: consumes enum/string-list macros from `common.h` and `internal.h`; included with `CREATE_TRACE_POINTS` in `init.c`, so this header is both declaration and code-generation source for tracing.
- Integration role: purely observational, but tightly aligned to the runtime’s critical state changes. It is the best built-in instrumentation surface for debugging queue/ring corruption, unexpected execution-environment changes, and PM deadlocks.
- Risks: trace formatting assumes certain bit-encoding semantics, especially in `mhi_tryset_pm_state` where `__fls` converts a one-hot PM mask into an index-like symbolic value. If the PM representation changes, trace output becomes misleading even if runtime logic still compiles.
- Study notes: the events line up directly with hot paths in `main.c` and `pm.c`; when studying those files, mapping each tracepoint to its call site gives a good mental model of the runtime sequence.
