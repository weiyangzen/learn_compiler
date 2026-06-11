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

## `sources/bpf-next/kernel/trace/kprobe_event_gen_test.c`

- Purpose: self-contained test module exercising in-kernel dynevent generation for one kprobe and one kretprobe trace event.
- Important symbols/config:
  - Test targets: `gen_kprobe_test`, `gen_kretprobe_test`, both built around `KPROBE_GEN_TEST_FUNC` (`"do_sys_open"`).
  - Arch-specific argument encodings are selected by `CONFIG_X86_*`, `CONFIG_ARM64`, `CONFIG_ARM`, `CONFIG_RISCV`; unsupported arches set args to `NULL`.
  - Main flows: `test_gen_kprobe_cmd()`, `test_gen_kretprobe_cmd()`, `kprobe_event_gen_test_init()`, `kprobe_event_gen_test_exit()`.
  - Uses dynevent APIs: `kprobe_event_cmd_init()`, `kprobe_event_gen_cmd_start()/end()`, `kretprobe_event_gen_cmd_start()/end()`, `kprobe_event_add_fields()`, `kprobe_event_delete()`.
- Dependencies/integration:
  - Depends on trace event core (`trace_get_event_file()`, `trace_put_event_file()`, `trace_array_set_clr_event()`).
  - Loads as a module and leaves enabled trace events visible in the tracing instance until module exit.
- Risks:
  - The second-stage init failure path only cleans up the kretprobe event; the earlier `gen_kprobe_test` event is left active/created if `test_gen_kretprobe_cmd()` fails.
  - Architecture support is partial; unsupported arches pass `NULL` field specs, so this test is not architecture-neutral.
  - The target function name is hard-coded, so it depends on symbol availability under the built kernel.
- Study notes:
  - Good minimal reference for programmatic kprobe-event creation: build command buffer, create event, get `trace_event_file`, enable event, then reverse those steps on teardown.

## `sources/bpf-next/kernel/trace/pid_list.c`

- Purpose: implementation of a sparse PID membership structure used by tracing filters, optimized for lockless reads and bounded allocation churn.
- Important symbols/config:
  - Core operations: `trace_pid_list_is_set()`, `trace_pid_list_set()`, `trace_pid_list_clear()`, `trace_pid_list_next()`, `trace_pid_list_first()`, `trace_pid_list_alloc()`, `trace_pid_list_free()`.
  - Internal helpers manage chunk caches: `get_upper_chunk()`, `get_lower_chunk()`, `put_upper_chunk()`, `put_lower_chunk()`, `pid_list_refill_irq()`.
  - PID addressing logic: `pid_split()` and `pid_join()` mirror constants from `pid_list.h`.
- Dependencies/integration:
  - Uses `seqcount_raw_spinlock_t` plus `raw_spinlock_t`: readers retry without taking the lock; writers serialize updates.
  - Uses `irq_work` to refill free chunk caches outside scheduler/runqueue-locked contexts.
  - Included by trace PID filtering code in `ftrace.c`.
- Risks:
  - `trace_pid_list_set()` can fail with `-ENOMEM` if caches are empty before async refill completes.
  - `trace_pid_list_next()` scans the sparse hierarchy under raw spinlock; large sparse searches may be expensive.
  - Correctness depends on every mutation being wrapped by `write_seqcount_begin/end`.
- Study notes:
  - This is effectively a three-level sparse bitmap for 30-bit PIDs, with reusable chunk pools to avoid allocation in sensitive contexts.
  - Read-path shape is simple: split PID, read `upper[upper1]`, then `data[upper2]`, then test a bit.

## `sources/bpf-next/kernel/trace/pid_list.h`

- Purpose: internal layout/specification for the sparse PID bitmap used by tracing.
- Important symbols/config:
  - Bit partitioning: `UPPER_BITS=8`, `LOWER_BITS=14`, with `UPPER1_SHIFT`, `UPPER2_SHIFT`, `LOWER_MASK`, `UPPER_MASK`.
  - Capacity assumption: `MAX_PID` is `1 << 30`, matching the comment that traceable PIDs fit in 30 bits.
  - Storage types:
    - `union lower_chunk`: one 14-bit slice as a 2 KB bitmask.
    - `union upper_chunk`: array of `UPPER2_SIZE` pointers to lower chunks.
    - `struct trace_pid_list`: top-level `upper[]` table, freelists, lock, seqcount, and refill work item.
  - Allocation tuning: `CHUNK_ALLOC` and `CHUNK_REALLOC`.
- Dependencies/integration:
  - Consumed only by internal tracing code; comments explicitly say not to include directly.
  - Assumptions here drive the algorithms in `pid_list.c`.
- Risks:
  - Layout depends on PID width assumptions and on `BITS_PER_LONG` sizing for bitmap storage.
  - Freelist thresholds are tuning constants; too-small caches increase allocation pressure in hot paths.
- Study notes:
  - The comments are important: they explain the page-table-like design and why freelists exist.
  - Useful mental model: `upper1` picks a second-level table, `upper2` picks a bitmap page, `lower` picks a bit.

## `sources/bpf-next/kernel/trace/power-traces.c`

- Purpose: tracepoint definition/exports translation unit for power-related trace events.
- Important symbols/config:
  - `#define CREATE_TRACE_POINTS` before including `<trace/events/power.h>` causes the actual tracepoint instances to be generated here.
  - Exports three tracepoints: `suspend_resume`, `cpu_idle`, `cpu_frequency`.
- Dependencies/integration:
  - Depends on the generated trace event declarations in `trace/events/power.h`.
  - `EXPORT_TRACEPOINT_SYMBOL_GPL()` makes these tracepoints available to GPL modules and other kernel subsystems.
- Risks:
  - This file is intentionally minimal; the main ABI sensitivity is the exported tracepoint names and the event definitions they bind to.
- Study notes:
  - Standard Linux tracepoint pattern: one C file defines `CREATE_TRACE_POINTS`, includes the event header, and exports selected tracepoints.
