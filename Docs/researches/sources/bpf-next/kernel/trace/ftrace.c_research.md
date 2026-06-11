# Research: sources/bpf-next/kernel/trace/ftrace.c

Source group: `group-003943-96d48d22018e`
Grouped report: `Docs/researches/groups/group-003943-96d48d22018e_research.md`

## `sources/bpf-next/kernel/trace/ftrace.c`

- Purpose: main implementation of kernel function tracing (`ftrace`) infrastructure. It manages registration of `ftrace_ops`, callsite patching, filter/notrace hashes, direct-call and trampoline modes, PID filtering, module lifecycle handling, tracefs/sysctl plumbing, and optional function profiling.
- Important symbols/config:
  - Global state: `ftrace_enabled`, `ftrace_disabled`, `ftrace_lock`, `ftrace_ops_list`, `ftrace_trace_function`, `global_ops`.
  - Registration path: `__register_ftrace_function()`, `__unregister_ftrace_function()`, `ftrace_startup()`, `ftrace_shutdown()`, `update_ftrace_function()`.
  - Dynamic tracing core: `struct dyn_ftrace`, `struct ftrace_page`, `ftrace_process_locs()`, `ftrace_replace_code()`, `ftrace_modify_all_code()`, `ftrace_get_addr_new()/curr()`.
  - Filtering: `struct ftrace_hash`, `ftrace_set_filter*()`, `ftrace_set_notrace*()`, `ftrace_hash_move()`, `ftrace_ops_test()`, regex/tracefs helpers.
  - Advanced modes: `FTRACE_OPS_FL_IPMODIFY`, `FTRACE_OPS_FL_DIRECT`, trampoline lookup/update helpers, `direct_functions` hash.
  - Config gates heavily change behavior: `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_FUNCTION_PROFILER`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_MODULES`, `CONFIG_SYSCTL`.
- Dependencies/integration:
  - Depends on arch hooks such as `arch_ftrace_update_code()`, `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_modify_call()`, `arch_ftrace_update_trampoline()`.
  - Integrates with tracefs (`set_ftrace_filter`, `enabled_functions`, graph filter files), sysctl (`kernel.ftrace_enabled`), kallsyms/module symbol lookup, perf ksymbol/text-poke notifications, scheduler tracepoints for PID filtering, and function graph tracing.
  - `ftrace_internal.h` supplies internal prototypes/macros used by other trace code.
- Risks/behavioral edges:
  - Concurrency is subtle: RCU, `synchronize_rcu_tasks*()`, stop-machine/code patching, and per-record flag accounting must stay consistent.
  - `IPMODIFY`, direct calls, trampolines, and `CALL_OPS` are mutually constrained; conflict handling is distributed across multiple helpers.
  - Filter updates can affect shared/global hashes and managed subops, so ownership of `func_hash` matters.
  - Module unload/init-memory free paths mutate record tables and scrub hashes; stale references are a real hazard if ordering changes.
- Study notes:
  - Read in layers: ops registration/update path, record/hash bookkeeping, code patching path, user interfaces, then module/PID/profiler extensions.
  - The key invariant is that `dyn_ftrace.flags` mirrors both desired state and currently patched state (`*_EN` bits), and patching decisions flow through `ftrace_check_record()`.
