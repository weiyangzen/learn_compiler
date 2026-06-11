# Research: sources/bpf-next/kernel/trace/bpf_trace.c

Source group: `group-003942-4dd85384ef03`
Grouped report: `Docs/researches/groups/group-003942-4dd85384ef03_research.md`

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
