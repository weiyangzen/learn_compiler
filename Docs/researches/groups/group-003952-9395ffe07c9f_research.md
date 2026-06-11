## `sources/bpf-next/kernel/trace/trace_probe.c`
Purpose: shared implementation for probe-based dynamic trace events. It parses user probe arguments into `fetch_insn` programs, resolves BTF-backed argument types, manages probe-event metadata, builds print formats, and links probes to trace event calls.

Important symbols/configuration: `probe_fetch_types[]` defines supported scalar/string/symbol fetch types; `trace_probe_log_*()` and `trace_probe_err_text[]` centralize parser diagnostics under `dyn_event_ops_mutex`; `traceprobe_parse_probe_arg()` and `traceprobe_expand_meta_args()` are the main command parsers; `CONFIG_PROBE_EVENTS_BTF_ARGS` gates BTF-based argument/field parsing (`query_btf_context()`, `parse_btf_arg()`, `parse_btf_field()`); `CONFIG_HAVE_FUNCTION_ARG_ACCESS_API` gates return-probe entry argument capture via `probe_entry_arg` and `store_trace_entry_data()`.

Dependencies/integration: relies on `trace_probe.h` data structures and error codes, `trace_btf.h`, tracing core helpers such as `trace_define_field()`, `register_trace_event()`, event/file lists, ring-buffer print formatting, and kallsyms for late symbol resolution in `traceprobe_update_arg()`. It is the parser/backend used by kprobe/uprobe/eprobe/fprobe style frontends.

Risks: parser state is intricate and highly offset-sensitive; many paths mutate input strings in place; BTF field walking mixes pointer/dot semantics and bitfield tracking, so off-by-one or missing `FETCH_OP_END` handling would be subtle. Entry-arg caching for return probes assumes a strict `[ARG, ST_EDATA]` sequence layout. Symbol resolution is deferred, so stale/unresolvable symbols fail later.

Study notes: the core pipeline is `parse_probe_arg_type()` -> `parse_probe_arg()` -> BTF/type adjustments -> `finalize_fetch_insn()`. Read this together with `trace_probe_tmpl.h`, which executes the generated instruction streams.

## `sources/bpf-next/kernel/trace/trace_probe.h`
Purpose: public/common definitions for probe-based tracing: limits, fetch opcodes, type descriptors, probe argument/event structs, parse context, logging helpers, and exported APIs.

Important symbols/configuration: size and naming limits (`MAX_TRACE_ARGS`, `MAX_ARGSTR_LEN`, `MAX_PROBE_EVENT_SIZE`); `enum fetch_op` defines the mini bytecode stages from load/deref/store/modify/loop; `struct fetch_insn`, `struct fetch_type`, `struct probe_arg`, `struct trace_probe`, and `struct traceprobe_parse_context` are the central ABI between parser and runtime; parse-mode flags (`TPARG_FL_*`) distinguish kernel/user, entry/return, trace-event, fprobe, and tracepoint contexts.

Dependencies/integration: pulls in tracing core headers plus BTF, kprobes, perf, ptrace, tracefs. Macros like `DEFINE_FIELD` and `ASSIGN_FETCH_TYPE*` are used by probe implementations and by `trace_probe.c`.

Risks: the header duplicates `MAX_ARRAY_LEN` twice; consumers must respect flag constraints documented in comments because many helpers assume mutually exclusive combinations. `struct trace_probe` has a flexible-array layout, so allocation sites must size it correctly.

Study notes: this file is the best index for probe internals. The fetch-op staging in comments maps directly to the executor in `trace_probe_tmpl.h`.

## `sources/bpf-next/kernel/trace/trace_probe_kernel.h`
Purpose: kernel/user memory helpers for probe fetch execution, especially string-length discovery, string copy, and fault-tolerant memory reads.

Important symbols/configuration: `fetch_store_strlen[_user]()`, `fetch_store_string[_user]()`, `probe_mem_read[_user]()`, and `set_data_loc()`; `CONFIG_ARCH_HAS_NON_OVERLAPPING_ADDRESS_SPACE` changes whether low addresses are treated as userspace and redirected to user-safe helpers.

Dependencies/integration: depends on `trace_probe.h` definitions like `MAX_STRING_SIZE`, `make_data_loc()`, and `get_loc_data()`. Intended to be included by probe-specific runtime code that instantiates `trace_probe_tmpl.h`.

Risks: address-space heuristics depend on `TASK_SIZE`; mixed kernel/user addressing on unusual architectures is sensitive. String helpers rely on caller-populated `u32` data_loc headers.

Study notes: this file is runtime-only support, not parsing. It pairs with string/deref store ops emitted by `trace_probe.c`.

## `sources/bpf-next/kernel/trace/trace_probe_tmpl.h`
Purpose: inline interpreter template for executing `fetch_insn` programs produced by probe parsers.

Important symbols/configuration: `fetch_store_raw()`, `fetch_apply_bitfield()`, `process_common_fetch_insn()`, `process_fetch_insn_bottom()`, `__get_data_size()`, and `store_trace_args()`. The staged execution model matches `fetch_op`: load -> deref -> store -> bitfield modify -> array loop.

Dependencies/integration: requires callsite-specific `process_fetch_insn()` plus memory/string primitives declared in this template and usually defined via `trace_probe_kernel.h` and frontend-specific code. Consumes `struct trace_probe` / `probe_arg` layouts from `trace_probe.h`.

Risks: array/string looping is subtle: `FETCH_OP_LP_ARRAY` reuses stage-2/3 state and updates `data_loc` via `update_data_loc()`. Any mismatch between parser-emitted op sequences and this executor returns `-EILSEQ`. Faults from `probe_mem_read*()` are mostly propagated but some store paths ignore copy return values.

Study notes: if generated probe behavior is unclear, inspect emitted ops against `process_fetch_insn_bottom()`. This is the actual semantics.

## `sources/bpf-next/kernel/trace/trace_recursion_record.c`
Purpose: records and exposes unique recursion incidents detected by ftrace, with a tracefs file for inspection and truncation-based clearing.

Important symbols/configuration: `recursed_functions[]`, `nr_records`, and `cached_function` implement a bounded, racy-but-safe cache; `ftrace_record_recursion()` appends new `(ip,parent_ip)` pairs with `cmpxchg`; `recursed_functions_fops` exposes `recursed_functions` via seq_file; `CONFIG_FTRACE_RECORD_RECURSION_SIZE` fixes storage capacity.

Dependencies/integration: uses tracefs creation (`trace_create_file()`), `trace_seq` symbol printing, and is exported with `EXPORT_SYMBOL_GPL(ftrace_record_recursion)` for ftrace core use.

Risks: deliberate races trade exactness for lockup avoidance. Clearing sets `nr_records = -1` as a temporary disabled state; comments acknowledge windows where entries may be lost or zeroed.

Study notes: good example of low-overhead diagnostic recording under recursion-sensitive conditions. Read the large race comment in `ftrace_record_recursion()` carefully.

## `sources/bpf-next/kernel/trace/trace_remote.c`
Purpose: implements tracefs-backed “remote tracing” for external producers (firmware/hypervisor/etc.) that write into tracefs-compatible ring buffers which the kernel reads, formats, and exposes.

Important symbols/configuration: `struct trace_remote` owns callbacks, remote ring buffer state, reader counts, locking, tracefs/eventfs nodes, and event metadata; `trace_remote_register()` is the main entry point; `trace_remote_load()/try_unload()/enable_tracing()/disable_tracing()` manage buffer lifecycle; `struct trace_remote_iterator` supports consuming (`trace_pipe`) and non-consuming (`trace`) readers; `TRACEFS_DIR` is `"remotes"`.

Dependencies/integration: depends on `linux/trace_remote.h`, ring-buffer remote APIs (`ring_buffer_alloc_remote`, iterators, poll/consume/peek), tracefs/eventfs, and `remote_event` descriptors with per-event `print` callbacks and field metadata. `trace_remote_alloc_buffer()` and `trace_remote_free_buffer()` are helper APIs exported for callback implementations.

Risks: lifecycle is lock-heavy and stateful. Buffer unload is suppressed while tracing, readers exist, or unread data remains. Per-CPU reader locks are allocated lazily. Event lookup requires events sorted by ascending `id`; `trace_remote_attach_events()` enforces that. Error cleanup in tracefs/eventfs registration is partial and caller-visible failures can leave earlier setup intact.

Study notes: the two reader modes matter. `trace_pipe` consumes live data and schedules periodic polling; `trace` snapshots iteration state via `ring_buffer_iter_*`. Event formatting uses synthetic “format” files built from `remote_event.fields`.

## `sources/bpf-next/kernel/trace/trace_sched_switch.c`
Purpose: captures task command lines and TGIDs around scheduler events, maintains lookup maps, and exposes saved mappings through tracefs.

Important symbols/configuration: reference-counted registration via `sched_cmdline_ref`, `sched_tgid_ref`, `tracing_start_*_record()` and `tracing_stop_*_record()`; `probe_sched_switch()` and `probe_sched_wakeup()` feed `tracing_record_taskinfo_sched_switch()`; `saved_cmdlines_buffer` stores a ring of command names keyed through pid maps; `tgid_map` / `tgid_map_max` map pid to last-seen tgid.

Dependencies/integration: subscribes to `sched_wakeup`, `sched_wakeup_new`, and `sched_switch` tracepoints; exports helpers used by other tracers (`tracing_record_cmdline`, `trace_find_cmdline`, `trace_find_tgid`). Exposes seq_file readers through `tracing_saved_tgids_fops`, `tracing_saved_cmdlines_fops`, and a writable size control.

Risks: cmdline storage is deliberately lossy and pid-hash based (`PID_MAX_DEFAULT` mask), so collisions produce `<...>`. Locking requirements are strict: command-line capture expects preemption disabled and uses `arch_spin_trylock()` to avoid scheduler-path stalls, meaning updates may be skipped and retried later through per-CPU `trace_taskinfo_save`.

Study notes: there are two separate caches with different concurrency models. The tgid map uses acquire/release publication; the cmdline map is a bounded overwrite ring.

## `sources/bpf-next/kernel/trace/trace_sched_wakeup.c`
Purpose: implements the `wakeup`, `wakeup_rt`, and `wakeup_dl` latency tracers, measuring time from wakeup to actual scheduling and optionally capturing function/graph traces around the critical path.

Important symbols/configuration: global tracer state in `wakeup_trace`, `wakeup_task`, `wakeup_cpu`, `wakeup_prio`, `wakeup_rt`, `wakeup_dl`, `tracing_dl`, protected by `wakeup_lock`; `probe_wakeup()`, `probe_wakeup_sched_switch()`, and `probe_wakeup_migrate_task()` form the scheduler hooks; optional `CONFIG_FUNCTION_TRACER` and `CONFIG_FUNCTION_GRAPH_TRACER` add function/graph tracing support and custom output.

Dependencies/integration: uses scheduler tracepoints, ring-buffer reservation of `TRACE_WAKE`/`TRACE_CTX`, stack tracing, max-latency snapshot infrastructure (`update_max_tr()`), and tracer registration via `register_tracer()` in `init_wakeup_tracer()`.

Risks: heavily dependent on ordering/barriers. `tracer_enabled` and `wakeup_task` use `smp_rmb()/smp_wmb()` to avoid stale cross-CPU observations. Global singleton state plus `wakeup_busy` means only one wakeup-style tracer instance can initialize at a time. Function tracing integration adds recursion/disabled-count complexity.

Study notes: this is a classic latency tracer, not just an event logger. The key path is “record wakeup candidate in `probe_wakeup()`” then “finalize latency if that task gets scheduled in `probe_wakeup_sched_switch()`”.

## `sources/bpf-next/kernel/trace/trace_selftest.c`
Purpose: large in-kernel selftest suite for tracing subsystems, covering buffer sanity, dynamic ftrace ops/filtering, recursion behavior, save-regs handling, function-graph storage, irq/preempt/wakeup tracers, and assorted startup tests.

Important symbols/configuration: `trace_test_buffer*()` validates ring-buffer contents; `trace_selftest_startup_function()` and `trace_selftest_startup_function_graph()` exercise tracer startup; `CONFIG_DYNAMIC_FTRACE` gates dynamic filter/op tests; `CONFIG_FUNCTION_GRAPH_TRACER` gates graph storage tests; `CONFIG_IRQSOFF_TRACER`, `CONFIG_PREEMPT_TRACER`, `CONFIG_SCHED_TRACER`, and `CONFIG_BRANCH_TRACER` gate tracer-specific startup checks.

Dependencies/integration: deeply tied to ftrace APIs (`register_ftrace_function`, graph ops, direct calls), tracing core start/stop/reset, and the helper functions defined in `trace_selftest_dynamic.c` (`DYN_FTRACE_TEST_NAME*`). Included into `trace.c` rather than built standalone.

Risks: tests manipulate global tracing state (`ftrace_enabled`, filters, graph hooks, tracing on/off). Failure paths often call `ftrace_kill()` or `ftrace_graph_stop()`, so these are invasive boot/runtime diagnostics. Several tests depend on timing/sleep and may be architecture-sensitive.

Study notes: best read by feature area, not top-to-bottom. The dynamic ftrace ops tests show intended semantics for filter composition and recursion flags.

## `sources/bpf-next/kernel/trace/trace_selftest_dynamic.c`
Purpose: provides two simple noinline, noclone functions used as stable instrumentation targets by selftests.

Important symbols/configuration: `DYN_FTRACE_TEST_NAME()` and `DYN_FTRACE_TEST_NAME2()` each just return 0 but are compiled so mcount/ftrace hooks can attach predictably.

Dependencies/integration: referenced throughout `trace_selftest.c` for dynamic ftrace, filter, recursion, regs, and graph-storage tests.

Risks: essentially none beyond depending on compiler attributes preserving callsites.

Study notes: this file exists solely to keep selftest targets simple and discoverable.

## `sources/bpf-next/kernel/trace/trace_seq.c`
Purpose: implementation of `trace_seq`, a transactional formatting buffer used widely by tracing code for staged output before copying to seq_file or userspace.

Important symbols/configuration: `trace_print_seq()`, `trace_seq_printf()/vprintf()/bprintf()`, `trace_seq_puts()/putc()/putmem()/putmem_hex()`, `trace_seq_path()`, `trace_seq_to_user()`, `trace_seq_hex_dump()`, and `trace_seq_acquire()`. The common pattern saves `seq.len`, writes, and rolls back on overflow while setting `s->full`.

Dependencies/integration: wraps `seq_buf` and seq_file helpers from generic kernel infrastructure. Exported symbols are consumed throughout tracing code, including probe print functions and remote tracing.

Risks: semantics intentionally avoid partial writes, so callers must check overflow state or boolean return values. `trace_seq_acquire()` assumes caller knows exact length to commit and only warns on insufficient space.

Study notes: this is output infrastructure, not tracing policy. The rollback-on-overflow behavior is the key contract.

## `sources/bpf-next/kernel/trace/trace_snapshot.c`
Purpose: snapshot-buffer management for ftrace instances, including boot-time allocation flags, conditional snapshots, tracefs control files, max-latency buffer swapping, mmap exclusion, and ftrace “snapshot” trigger commands.

Important symbols/configuration: boot params `alloc_snapshot` and `ftrace_boot_snapshot`; `tracing_snapshot_instance[_cond]()` trigger buffer capture; `tracing_alloc_snapshot_instance()`, `free_snapshot()`, `tracing_arm_snapshot[_locked]()`, and `tracing_disarm_snapshot()` manage allocation/arming; `update_max_tr()` / `update_max_tr_single()` swap live and snapshot buffers; `snapshot_fops` and `snapshot_raw_fops` expose snapshot tracefs interfaces; `CONFIG_DYNAMIC_FTRACE` adds per-function snapshot probes.

Dependencies/integration: tightly coupled to `trace_array`, main/snapshot `array_buffer`s, ring-buffer resize/swap APIs, tracer callbacks, tracefs, fsnotify, and ftrace probe command registration.

Risks: snapshot state is concurrency-sensitive. `tr->mapped`, `tr->snapshot`, and `tr->cond_snapshot` coordinate mmap, manual snapshot, and conditional snapshot paths; misuse returns `-EBUSY`. Some operations require IRQs disabled and hold `tr->max_lock`. Boot-allocation selection logic is string-list based and easy to misread.

Study notes: distinguish three concepts: allocation of snapshot storage, arming permission to swap, and actual swap/update. Conditional snapshot support piggybacks on the same max-trace buffer.

## `sources/bpf-next/kernel/trace/trace_stack.c`
Purpose: stack tracer that records the maximum observed kernel stack depth and the call-chain layout responsible for it, with tracefs/sysctl controls and optional function filtering.

Important symbols/configuration: global `stack_dump_trace[]`, `stack_trace_index[]`, `stack_trace_max_size`, and `stack_trace_nr_entries`; `check_stack()` computes current depth and reconstructs per-frame sizes by scanning saved return addresses on the raw stack; `trace_ops` hooks ftrace via `stack_trace_call()`; tracefs files `stack_max_size`, `stack_trace`, and optionally `stack_trace_filter`; boot param `stacktrace[_filter=...]`; sysctl `kernel.stack_tracer_enabled`.

Dependencies/integration: uses stacktrace APIs, ftrace, tracefs, sysctl, and arch details like `THREAD_SIZE`, `MCOUNT_INSN_SIZE`, and optional `ARCH_FTRACE_SHIFT_STACK_TRACER`.

Risks: architecture-dependent heuristics are central. The frame-reconstruction algorithm assumes return addresses can be found on the current task stack and may shift indices for LR-saving architectures. It explicitly avoids NMI and non-task stacks. Recursive tracing is prevented via per-CPU `disable_stack_tracer`.

Study notes: the long comment before `check_stack()` is the real design doc. Read it to understand why `stack_trace_index[]` stores offsets, not sizes directly.

## `sources/bpf-next/kernel/trace/trace_stat.c`
Purpose: generic infrastructure for one-shot tracer statistics exported as tracefs files, with per-open snapshotting/sorting into an rbtree for stable output order.

Important symbols/configuration: `struct stat_session` ties a `tracer_stat` provider to a tracefs file and a sorted `rb_root`; `stat_seq_init()` rebuilds the tree on each open; `insert_stat()` orders nodes by `tracer_stat.stat_cmp` or `dummy_cmp`; `register_stat_tracer()` / `unregister_stat_tracer()` manage lifecycle under `all_stat_sessions_mutex`.

Dependencies/integration: depends on `trace_stat.h` callback contract, tracefs, seq_file, rbtree, and tracing dentry initialization. Providers supply iteration, comparison, show, and optional release/header callbacks.

Risks: every file open rebuilds and duplicates stat entries, so provider callbacks must allocate/release correctly. No deduplication is enforced; ordering entirely depends on `stat_cmp`. Session destruction removes tracefs then frees all cached stats.

Study notes: the design is intentionally snapshot-per-open, not live iteration over tracer-owned data. That simplifies readers at the cost of open-time work.

## `sources/bpf-next/kernel/trace/trace_stat.h`
Purpose: public interface for statistic tracers.

Important symbols/configuration: `struct tracer_stat` defines the provider contract: `name`, `stat_start`, `stat_next`, optional `stat_cmp`, mandatory `stat_show`, optional `stat_release`, optional `stat_headers`; exports `register_stat_tracer()` and `unregister_stat_tracer()`.

Dependencies/integration: consumed by `trace_stat.c` and any tracer that wants a `trace_stat/<name>` file.

Risks: provider callbacks own allocation semantics; if `stat_release` is omitted for heap-backed entries, opens will leak. `cmp_func_t` ordering determines display sort direction.

Study notes: minimal but important API surface; pair with `trace_stat.c` to understand when callbacks run.

## `sources/bpf-next/kernel/trace/trace_synth.h`
Purpose: shared declarations for synthetic events.

Important symbols/configuration: `SYNTH_SYSTEM`, `SYNTH_FIELDS_MAX`, `STR_VAR_LEN_MAX`; `struct synth_field` tracks field typing, offsets, signedness, string/dynamic/stack properties; `struct synth_event` embeds `dyn_event`, field arrays, dynamic-field tracking, `trace_event_class`, `trace_event_call`, and owning tracepoint/module references; `find_synth_event()` is declared.

Dependencies/integration: depends on `trace_dynevent.h` and the generic tracing event-class/call machinery. This header establishes the in-memory model synthetic-event implementation files use.

Risks: flexible/event metadata is split across parallel arrays (`fields`, `dynamic_fields`) and counters, so consistency matters. `SYNTH_FIELDS_MAX` is a hard limit visible here.

Study notes: this header is structural only; behavior lives elsewhere. It shows synthetic events are first-class dyn_events with normal trace event call/class embedding.
