# Research: sources/bpf-next/kernel/trace/ftrace_internal.h

Source group: `group-003943-96d48d22018e`
Grouped report: `Docs/researches/groups/group-003943-96d48d22018e_research.md`

## `sources/bpf-next/kernel/trace/ftrace_internal.h`

- Purpose: private header exposing internal ftrace control entry points to other trace code.
- Important symbols/config:
  - Always declares `__register_ftrace_function()` and `__unregister_ftrace_function()`.
  - Under `CONFIG_FUNCTION_TRACER`, exports `ftrace_lock`, `global_ops`, `ftrace_startup()`, `ftrace_shutdown()`, `ftrace_ops_test()`, and subop helpers.
  - Under `!CONFIG_DYNAMIC_FTRACE`, `ftrace_startup()`/`ftrace_shutdown()` become macros that wrap register/unregister and directly toggle `FTRACE_OPS_FL_ENABLED`.
  - Function-graph hooks: `ftrace_graph_active`, `fgraph_update_pid_func()`.
- Dependencies/integration:
  - Couples generic tracing code to the dynamic/static ftrace implementation split in `ftrace.c`.
  - Consumers must respect config-dependent semantics; some APIs are no-ops or return `-EINVAL` when dynamic ftrace is absent.
- Risks:
  - Behavior changes materially by config branch; callers cannot assume subops or hash-based filtering exist.
  - The macro versions for non-dynamic tracing have side effects on `ops->flags`, unlike a pure function call.
- Study notes:
  - Treat this as the contract boundary for `kernel/trace/*` code that needs ftrace internals.
  - When debugging cross-file behavior, confirm which config branch compiled in before following control flow.
