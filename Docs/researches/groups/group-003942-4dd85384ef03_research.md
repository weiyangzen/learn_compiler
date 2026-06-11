## `sources/bpf-next/kernel/trace/bpf_trace.c`
Purpose: central tracing-side BPF glue for this kernel subset. The visible code implements tracing helpers, helper-prototype dispatch, verifier/prog ops for tracing program types, perf-event attachment, raw tracepoint dispatch, multi-kprobe/uprobe link plumbing, and several tracing-only kfuncs.

Important symbols/configuration:
- Dispatch/runtime:
  - `trace_call_bpf()` runs tracepoint/kprobe-attached program arrays with `bpf_prog_active` recursion suppression.
  - `trace_call_bpf_faultable()` is the faultable/sleepable variant using `rcu_tasks_trace`.
  - `BPF_TRACE_MAX_PROGS` limits programs attached to one trace event to 64.
- Helper implementations/prototypes:
  - Memory access helpers: `bpf_probe_read_user*`, `bpf_probe_read_kernel*`, compat variants under `CONFIG_ARCH_HAS_NON_OVERLAPPING_ADDRESS_SPACE`, and `bpf_probe_write_user`.
  - Output helpers: `bpf_trace_printk`, `bpf_trace_vprintk`, `bpf_seq_printf`, `bpf_seq_write`, `bpf_seq_printf_btf`, `bpf_snprintf_btf`, perf output/read helpers.
  - Context/task helpers: `bpf_get_current_task*`, `bpf_task_pt_regs`, `bpf_get_func_ip*`, `bpf_get_attach_cookie*`, `get_func_arg*`, `bpf_get_branch_snapshot`.
  - Signal/path helpers: `bpf_send_signal*`, `bpf_d_path`.
  - Dynptr kfuncs at the end provide user/kernel copy and string-copy variants into dynptrs.
- Verifier/prog ops:
  - `kprobe_verifier_ops`, `tracepoint_verifier_ops`, `raw_tracepoint_verifier_ops`, `raw_tracepoint_writable_verifier_ops`, `tracing_verifier_ops`, `perf_event_verifier_ops`.
  - Access control is type-specific via `*_is_valid_access()` and, for perf events, `pe_prog_convert_ctx_access()`.
- Multi-attach/session support:
  - `CONFIG_FPROBE`: `bpf_kprobe_multi_link`, `bpf_kprobe_multi_link_attach()`, per-link cookies/addrs, `fprobe` registration, session entry/exit support.
  - `CONFIG_UPROBES`: `bpf_uprobe_multi_link`, `bpf_uprobe_multi_link_attach()`, per-offset cookies/ref_ctr offsets, optional PID filtering.
  - Session-only kfuncs: `bpf_session_is_return()` and `bpf_session_cookie()` gated by `bpf_session_filter()` for kprobe/uprobe/ftrace-session attach types.

Dependencies and integration role:
- Heavily depends on BPF core (`struct bpf_prog`, helper proto tables, verifier ops), perf events, tracepoints, ftrace/fprobe, kprobes/uprobes, BTF, RCU flavors, module notifier infrastructure, and per-CPU state.
- Acts as the integration point mapping `enum bpf_func_id` to allowed helpers based on program type, attach type, sleepability, capabilities, lockdown state, and trampoline/raw-tracepoint context.
- Owns trace-event program array attach/detach (`perf_event_attach_bpf_prog`, `perf_event_detach_bpf_prog`) and raw tracepoint lookup, including module-provided raw tracepoints.

Risks:
- Context sensitivity is a major correctness boundary: many helpers differ between sleepable/non-sleepable, faultable/non-faultable, and irq/nmi-safe execution.
- Recursion/nesting is managed with per-CPU counters and bounded arrays (`bpf_trace_nest_level`, raw-tp nesting, event output nesting); overflow paths return `-EBUSY`.
- User memory write/signal helpers are intentionally restricted and easy to misuse; security gating relies on runtime checks plus capability/lockdown filtering.
- Multi-kprobe cookie lookup depends on sorting `addrs` and `cookies` consistently; subtle ordering bugs would break attach-cookie semantics.
- Module lifetime handling is explicit (`try_module_get`, notifier bookkeeping, `module_put`); missing a reference would create stale probe targets.

Study notes:
- Read this as three layers: helper bodies, helper selection (`*_func_proto()`), then attach/link/runtime plumbing.
- The visible `BPF_CALL_*` functions mostly define concrete helper ABI; the `struct bpf_func_proto` objects define verifier-facing contracts.
- The kprobe/uprobe multi-attach blocks are effectively BPF-facing wrappers around `fprobe`/`uprobe` registration plus per-run context enrichment.

## `sources/bpf-next/kernel/trace/bpf_trace.h`
Purpose: declares the `bpf_trace_printk` trace event used by tracing-side BPF printk helpers.

Important symbols/configuration:
- `TRACE_SYSTEM bpf_trace` names the trace subsystem.
- `TRACE_EVENT(bpf_trace_printk, ...)` defines one argument/event field:
  - `TP_PROTO(const char *bpf_string)`
  - `__string(bpf_string, bpf_string)`
  - `TP_printk("%s", __get_str(bpf_string))`
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE bpf_trace` make `define_trace.h` generate the tracepoint implementation correctly from this local header.

Dependencies and integration role:
- Consumed by `bpf_trace.c` via `#define CREATE_TRACE_POINTS` and `#include "bpf_trace.h"`.
- Provides the tracepoint backend for `trace_bpf_trace_printk(...)`, which `bpf_trace_printk()` and `bpf_trace_vprintk()` emit to.

Risks:
- The ABI is intentionally tiny: one formatted string only. Any change to field layout/name affects trace tooling expectations.
- This event is part of a tracing path; excessive use from BPF programs can create heavy trace output.

Study notes:
- This is a standard kernel trace-event definition header: declaration-only here, codegen occurs through `trace/define_trace.h`.
- Useful to pair with the helper implementations in `bpf_trace.c` to see the full printk data path.

## `sources/bpf-next/kernel/trace/error_report-traces.c`
Purpose: instantiates error-report tracepoints and exports one of them to GPL modules.

Important symbols/configuration:
- `#define CREATE_TRACE_POINTS` before including `<trace/events/error_report.h>` causes tracepoint definitions to be emitted in this translation unit.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(error_report_end);` exports the `error_report_end` tracepoint symbol.

Dependencies and integration role:
- Depends entirely on `trace/events/error_report.h` for the actual tracepoint declarations.
- Serves as the linker-visible implementation unit for the error-report tracepoint set, making at least `error_report_end` usable by GPL modules and tracing clients.

Risks:
- Very small file, but correctness depends on exactly one compilation unit defining `CREATE_TRACE_POINTS` for the header.
- Export choice is policy-sensitive: only `error_report_end` is exported here.

Study notes:
- This is tracepoint boilerplate rather than logic-heavy code; the interesting semantics live in the included trace-events header, which is not visible in this prompt.

## `sources/bpf-next/kernel/trace/fgraph.c`
Purpose: implements function graph tracing core, including the per-task shadow return stack, entry/return dispatch, multi-consumer `fgraph_ops` management, and direct-call optimization.

Important symbols/configuration:
- Shadow-stack encoding:
  - `SHADOW_STACK_SIZE`, `SHADOW_STACK_OFFSET`, `SHADOW_STACK_MAX_OFFSET`.
  - Metadata word layout uses `FGRAPH_FRAME_OFFSET_*`, `FGRAPH_TYPE_*`, `FGRAPH_INDEX_*`, `FGRAPH_DATA_*`.
  - Supports three word types: reserved, bitmap, and per-`fgraph_ops` data.
- Core stack/data helpers:
  - `fgraph_reserve_data()`, `fgraph_retrieve_data()`, `fgraph_retrieve_parent_data()`, `fgraph_get_task_var()`.
  - `get_ret_stack()` walks the encoded shadow stack backwards.
- Entry/return runtime:
  - `function_graph_enter_regs()` pushes a frame, calls all active `fgraph_ops`, and records a callback bitmap.
  - `__ftrace_return_to_handler()` pops the frame, dispatches return callbacks, and restores the original return address.
  - `ftrace_graph_stop()` permanently disables graph tracing via `kill_ftrace_graph`.
- Registration/state:
  - `fgraph_array[FGRAPH_ARRAY_SIZE]` and `fgraph_lru_*` manage up to 16 active indices.
  - `register_ftrace_graph()` / `unregister_ftrace_graph()` allocate indices, toggle direct/static-call mode, initialize stacks, and manage PM/sched-switch hooks.
  - `ftrace_graph_enable_direct()` / `ftrace_graph_disable_direct()` switch between single-direct-callback fast path and generic bitmap iteration.

Dependencies and integration role:
- Depends on ftrace, static calls/keys, task_struct shadow-stack fields (`ret_stack`, `curr_ret_stack`, `curr_ret_depth`), task list walking, CPU hotplug, PM notifier, and the sched-switch tracepoint.
- Provides the substrate used by higher-level consumers such as `fprobe` and general function-graph tracers to receive entry/return callbacks with per-task state.

Risks:
- Shadow-stack correctness is concurrency-sensitive; code uses barriers and careful update ordering so unwinders/interrupts never see impossible offsets.
- Overflow/stack exhaustion returns `-EBUSY` and increments `trace_overrun`; corrupted offsets or frame-pointer mismatch trigger `ftrace_graph_stop()` and may force panic paths.
- The direct-call optimization changes behavior when exactly one graph consumer exists; registration/unregistration sequencing must keep static-call targets coherent.
- `fgraph_reserve_data()` allows only one reservation path per entry callback chain position; misuse by consumers would corrupt return-time decoding.

Study notes:
- The first large comment is essential: it explains the custom shadow-stack encoding and how callback bitmaps and stored data coexist.
- Read registration and runtime together: `fgraph_ops::idx` is the key that ties bitmap bits, task vars, and reserved data back to a specific consumer.
- `ftrace_graph_ret_addr()` and related helpers show how unwinders recover original return addresses from graph-instrumented stacks.

## `sources/bpf-next/kernel/trace/fprobe.c`
Purpose: implements `fprobe`, a lightweight ftrace-based probe facility for function entry and optional return, with support for address/symbol/filter registration and module-safe teardown.

Important symbols/configuration:
- Global registries:
  - `fprobe_table` tracks probe instances by `struct fprobe *`.
  - `fprobe_ip_table` (`rhltable`) maps ftrace IPs to one or more `fprobe_hlist_node`s.
  - `fprobe_mutex` serializes registration/unregistration and table mutation.
- Two execution modes:
  - Pure entry probes use `fprobe_ftrace_ops` and `fprobe_ftrace_entry()` when `CONFIG_DYNAMIC_FTRACE_WITH_ARGS` or `_WITH_REGS` is available.
  - Entry+exit probes use shared `fprobe_graph_ops` with `fprobe_fgraph_entry()` and `fprobe_return()`, piggybacking on function graph tracing.
- Shadow-stack payload format for exit probes:
  - `write_fprobe_header()` / `read_fprobe_header()` store `struct fprobe *` plus entry-data size on the fgraph reserved-data area.
  - Archs may override the header encoding via `ARCH_DEFINE_ENCODE_FPROBE_HEADER`.
- Registration APIs:
  - `register_fprobe()`, `register_fprobe_ips()`, `register_fprobe_syms()`, `unregister_fprobe()`.
  - `fprobe_count_ips_from_filter()` counts symbol matches without registering.
  - Address discovery uses `get_ips_from_filter()` and `get_ftrace_locations()`.

Dependencies and integration role:
- Built on ftrace, function graph tracing, kallsyms/module kallsyms, `rhltable`, RCU, and optional kprobe-sharing semantics (`fprobe_shared_with_kprobes()` path).
- `fprobe_fgraph_entry()` uses `fgraph_reserve_data()` from `fgraph.c` to preserve per-probe entry data until function return.
- Module notifier cleanup removes probes whose target text is unloading and updates ftrace filter sets accordingly.

Risks:
- Registration/removal must keep three things in sync: hash tables, ftrace/fgraph filter IPs, and RCU-visible node lifetime. Failure paths call `synchronize_rcu()` or use `kfree_rcu()` for safety.
- Entry-only vs exit-enabled probes are tracked separately (`nr_ftrace_fprobes`, `nr_fgraph_fprobes`); wrong accounting would leak registrations or remove shared hooks too early.
- Exit probe dispatch depends on shadow-stack header decoding; size mismatches or stale `struct fprobe *` references are guarded but still high impact.
- Pattern-based registration increments module refs per matched symbol; callers rely on cleanup to avoid dangling module text targets.

Study notes:
- The main design split is “ftrace fast path for entry-only” versus “fgraph path when returns are needed.”
- `fprobe_init()` normalizes `entry_data_size` to `sizeof(long)` alignment and resolves each requested address through `ftrace_location()`, which is the actual patchable probe point.
- Module unload handling is not optional here; read `fprobe_module_callback()` to understand how probe nodes are detached before code disappears.
