## `sources/bpf-next/kernel/trace/trace_irqsoff.c`
Purpose: implements latency tracers for `irqsoff`, `preemptoff`, and combined `preemptirqsoff`, measuring longest critical sections while IRQs or preemption stay disabled.

Important symbols/configuration: `irqsoff_trace`, `tracer_enabled`, per-CPU `tracing_cpu`, `max_trace_lock`, `max_sequence`, `trace_type`, `start_critical_timing()`, `stop_critical_timing()`, `check_critical_timing()`, and tracer descriptors `irqsoff_tracer`, `preemptoff_tracer`, `preemptirqsoff_tracer`. Behavior is heavily gated by `CONFIG_IRQSOFF_TRACER`, `CONFIG_PREEMPT_TRACER`, `CONFIG_FUNCTION_TRACER`, and `CONFIG_FUNCTION_GRAPH_TRACER`.

Dependencies: core tracing APIs from `trace.h`, ftrace function and graph tracing, `trace/events/preemptirq.h`, kallsyms, kprobes annotations (`NOKPROBE_SYMBOL`), and per-CPU / spinlock primitives.

Integration role: hooks low-level preempt/IRQ on/off transitions via exported `start_critical_timings()`, `stop_critical_timings()`, `tracer_hardirqs_on/off()`, and `tracer_preempt_on/off()`. It registers tracer types at `core_initcall`, manages trace flags, and optionally switches between normal function tracing and function-graph output.

Risks: heavy reliance on recursion suppression via `data->disabled` and `tracing_cpu`; incorrect sequencing would self-trace or corrupt max-latency capture. `max_sequence` is used to discard disturbed measurements, so concurrent maxima can be intentionally skipped. Graph mode is restricted to the global instance.

Study notes: `report_latency()` chooses threshold-vs-max policy; `func_prolog_dec()` is the common fast-path gate; `__irqsoff_tracer_init()` forces overwrite/latency/pause flags; the “max latency” path captures both function and stack context before updating `tr->max_latency`.

## `sources/bpf-next/kernel/trace/trace_kdb.c`
Purpose: adds a KDB command, `ftdump`, to dump ftrace ring-buffer contents while in debugger context.

Important symbols/configuration: static iterator `iter`, per-CPU `buffer_iter[]`, `ftrace_dump_buf()`, `kdb_ftdump()`, and command table entry `ftdump_cmd`. Uses `TRACE_FILE_LAT_FMT` formatting and supports optional skip-count and CPU selection.

Dependencies: KDB/KGDB APIs, `trace.h`, `trace_output.h`, ring-buffer read iterators, and trace iterator helpers such as `trace_find_next_entry_inc()` and `print_trace_line()`.

Integration role: temporarily disables tracing around the dump via `tracer_tracing_disable()/enable()`, resets the global iterator, and reads either all CPUs or one selected CPU from the live trace buffer.

Risks: explicitly clears `TRACE_ITER(SYM_USEROBJ)` to avoid user-memory lookups in panic/debug contexts. Argument parsing is slightly non-obvious because `argc` includes the command token while `argv[1]`/`argv[2]` are used for optional parameters.

Study notes: negative `skip_entries` means “show only the last N entries” by first computing total entries; cleanup always finishes per-CPU ring-buffer readers before returning.

## `sources/bpf-next/kernel/trace/trace_kprobe.c`
Purpose: implements dynamic kprobe/kretprobe trace events, including command parsing, registration, enable/disable, tracefs interfaces, perf/BPF integration, boot-time setup, and self-test plumbing.

Important symbols/configuration: `struct trace_kprobe`, `trace_kprobe_ops` for dynevents, `alloc_trace_kprobe()`, `register_trace_kprobe()`, `unregister_trace_kprobe()`, `trace_kprobe_create_internal()`, dispatcher callbacks `kprobe_dispatcher()` / `kretprobe_dispatcher()`, and tracefs ops for `kprobe_events` and `kprobe_profile`. Key config gates include `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_PERF_EVENTS`, and `CONFIG_FTRACE_STARTUP_TEST`.

Dependencies: dynevent layer, trace-probe helpers/templates, kprobes/kretprobes, kallsyms, module notifier APIs, security lockdown checks, perf event hooks, BPF callback paths, and trace event registration/output machinery.

Integration role: turns user/kernel commands like `p:...` and `r:...` into trace events under system `kprobes`, exposes profile/hit counters, supports boot-time `kprobe_event=` definitions, re-registers probes when modules load, and exposes helper APIs such as `kprobe_event_cmd_init()`, `kprobe_event_delete()`, and `create_local_trace_kprobe()`.

Risks: command parsing is complex and error-prone by design, especially symbol-plus-offset, `%return`, maxactive, meta-arg expansion, and duplicate/sibling probe merging. Registration has many failure modes (`-ENOENT`, non-unique symbols, notrace functions, lockdown, enabled-event removal). Return probes must handle the race where `get_kretprobe(ri)` becomes `NULL`.

Study notes: `validate_probe_symbol()` and `number_of_same_symbols()` are the key ambiguity checks; `append_trace_kprobe()` merges multiple physical probes into one logical event only when arg layouts match; trace/perf delivery is controlled by `TP_FLAG_TRACE` / `TP_FLAG_PROFILE`; boot events are created at early init, then enabled by matching `trace_event_file` entries.

## `sources/bpf-next/kernel/trace/trace_kprobe_selftest.c`
Purpose: provides the concrete function used by the kprobe self-tests.

Important symbols/configuration: `kprobe_trace_selftest_target()` returns the sum of six integers. The comment states the file is intentionally a separate compilation unit so it can be built with `CC_FLAGS_FTRACE`.

Dependencies: only its header declaration.

Integration role: called by `trace_kprobe.c` self-test code to validate both entry and return kprobes and expected hit counts.

Risks: minimal; the only functional requirement is remaining probeable and having a predictable return value.

Study notes: this file exists mainly to control compilation/probing properties, not algorithmic behavior.

## `sources/bpf-next/kernel/trace/trace_kprobe_selftest.h`
Purpose: declares the kprobe self-test target function and documents why it lives in a separate translation unit.

Important symbols/configuration: prototype for `kprobe_trace_selftest_target(int a1, ... int a6)`.

Dependencies: none beyond consumers including this header.

Integration role: shared contract between the self-test implementation file and `trace_kprobe.c`.

Risks: minimal; ABI mismatch here would break self-test compilation or probe expectations.

Study notes: the comment is the main value: probeability depends on build flags, not just source shape.

## `sources/bpf-next/kernel/trace/trace_mmiotrace.c`
Purpose: implements the `mmiotrace` tracer, recording MMIO read/write/map events and emitting a custom textual stream including PCI device headers.

Important symbols/configuration: `mmio_trace_array`, overrun bookkeeping (`overrun_detected`, `prev_overruns`, `dropped_count`), lifecycle hooks `mmio_trace_init/reset/start`, pipe hooks `mmio_pipe_open()` / `mmio_close()` / `mmio_read()`, print helpers for RW/MAP/MARK records, and exported writers `mmio_trace_rw()`, `mmio_trace_mapping()`, `mmio_trace_printk()`.

Dependencies: `linux/mmiotrace.h`, PCI enumeration helpers, trace buffer/ring buffer APIs, `trace_output.h`, and tracer registration.

Integration role: registers tracer `mmiotrace`, enables/disables underlying MMIO instrumentation, prints PCI topology first through `pipe_open` state, then streams trace entries from the tracing buffer.

Risks: `mmio_trace_rw()` and `mmio_trace_mapping()` assume `mmio_trace_array` is valid when called. Event loss is tracked partly through local `dropped_count` and partly through ring-buffer overruns, so “lost events” reporting is best-effort and delayed. The comment notes `mmio_close()` is not called on pipe close.

Study notes: header iteration is stateful via `struct header_iter`; output format is domain-specific (`R/W/MAP/UNMAP/MARK` lines), not generic trace formatting.

## `sources/bpf-next/kernel/trace/trace_nop.c`
Purpose: defines the simplest tracer, `nop`, mainly as a minimal tracer and option-handling example.

Important symbols/configuration: tracer options `TRACE_NOP_OPT_ACCEPT` / `TRACE_NOP_OPT_REFUSE`, `nop_opts[]`, `nop_flags`, `nop_trace`, and `nop_set_flag()`.

Dependencies: tracing core and module/ftrace headers.

Integration role: registers a tracer with no runtime tracing behavior, but with configurable `trace_options` callbacks that either accept or reject specific test flags.

Risks: none operationally; it is intentionally inert. `ctx_trace` is assigned but unused in this file.

Study notes: useful as a reference for `struct tracer_flags`, `struct tracer_opt`, and `set_flag` semantics: returning `0` accepts and lets the core update the bit, returning `-EINVAL` rejects.

## `sources/bpf-next/kernel/trace/trace_osnoise.c`
Purpose: implements the `osnoise` tracer and optional `timerlat` tracer, measuring runtime lost to interrupts/softirqs/threads and timer wakeup latency, with tracefs controls, per-CPU threads, and event hooks.

Important symbols/configuration: instance registry `osnoise_instances`; per-CPU runtime state `per_cpu_osnoise_var` and `per_cpu_timerlat_var`; global config `osnoise_data`; option bits in `osnoise_options`; core sampling paths `run_osnoise()`, `timerlat_irq()`, `timerlat_main()`, and event hooks for IRQ, softirq, sched switch, and migration. Major config gates are `CONFIG_TIMERLAT_TRACER`, `CONFIG_PREEMPT_RT`, `CONFIG_STACKTRACE`, and `CONFIG_HOTPLUG_CPU`.

Dependencies: kthreads, hrtimers, sched/irq/softirq tracepoints, tracefs, cpumasks, ring-buffer tracing APIs, `trace/events/osnoise.h`, and architecture-specific IRQ vector hooks when present.

Integration role: registers tracers `osnoise` and `timerlat`, creates tracefs control files under `osnoise/`, manages background sampling threads or user-thread mode (`timerlat_fd`), records custom trace records plus tracepoints, updates `tr->max_latency`, and can stop tracing or panic on configured thresholds.

Risks: concurrency is central. The code carefully uses `int_counter`, barriers, RCU lists, CPU hotplug hooks, and interface locks to avoid inconsistent timestamps and lifetime issues. Negative durations are treated as taint-worthy evidence of races. User-space timerlat mode is fragile around CPU migration and deliberately stops tracing on violations. Many behaviors depend on whether workload threads are kernel threads or user threads.

Study notes: `get_int_safe_duration()` / `set_int_safe_time()` are the core accounting trick; “noise” is accumulated only when sample gaps exceed threshold; `osnoise_workload_start/stop()` centralize hook and thread lifecycle; timerlat measures both IRQ-context and thread-context latency and optionally dumps saved stack traces above `print_stack`.

## `sources/bpf-next/kernel/trace/trace_output.c`
Purpose: provides generic trace event registration and a large set of formatting/output helpers for built-in tracing record types.

Important symbols/configuration: event registry guarded by `trace_event_sem` and `event_hash`; registration APIs `register_trace_event()`, `unregister_trace_event()`, `ftrace_find_event()`; formatting helpers like `trace_print_flags_seq()`, `trace_print_bitmask_seq()`, `trace_print_context()`, `trace_print_lat_context()`, `seq_print_ip_sym()`, and per-event printers for `TRACE_FN`, `TRACE_CTX`, `TRACE_WAKE`, `TRACE_STACK`, `TRACE_USER_STACK`, `TRACE_HWLAT`, `TRACE_OSNOISE`, `TRACE_TIMERLAT`, `TRACE_BPUTS`, `TRACE_BPRINT`, `TRACE_PRINT`, `TRACE_RAW_DATA`, and `TRACE_FUNC_REPEATS`.

Dependencies: tracing core structures from `trace.h`, `trace_output.h`, BTF helpers (`trace_btf.h`) for argument pretty-printing, scheduler/mm helpers for user-IP lookup, kallsyms, and the kernel IDA/hash APIs.

Integration role: this is the central output layer translating ring-buffer entries into human-readable, raw, hex, or binary forms and registering the built-in trace event types during `init_events()`.

Risks: field printers must trust `iter->ent_size` and dynamic string offsets; the code has explicit overflow checks and `<OVERFLOW>` fallbacks. User-space symbol resolution (`SYM_USEROBJ`) walks VMAs and can fail or expose only partial context. BTF-based function argument printing is best-effort and limited by available arg registers and type support.

Study notes: `print_fields()` is the generic decoder for trace event fields; `trace_print_lat_fmt()` and timestamp helpers define the standard latency-trace prefixes; event type numbers above `__TRACE_LAST_TYPE` are dynamically allocated through `trace_event_ida`.

## `sources/bpf-next/kernel/trace/trace_output.h`
Purpose: public header for trace output helpers and trace event registry APIs used by other tracing code.

Important symbols/configuration: declarations for message-only printers, IP symbol printers, context/latency printers, `print_event_fields()`, event registry locks/finders, `trace_nop_print()`, and `trace_print_lat_fmt()`. Also defines `SEQ_PUT_FIELD` and `SEQ_PUT_HEX_FIELD`, plus the `print_function_args()` stub/real declaration split on `CONFIG_FUNCTION_TRACE_ARGS`.

Dependencies: `linux/trace_seq.h` and `trace.h`.

Integration role: shared interface layer consumed by tracers such as kprobe, kdb, and generic output code.

Risks: low; mostly ABI surface. Consumers must respect the config-dependent behavior of `print_function_args()`.

Study notes: the inline helpers `seq_print_ip_sym_offset()` and `_no_offset()` are convenience wrappers over flag manipulation.

## `sources/bpf-next/kernel/trace/trace_pid.c`
Purpose: implements PID filter helpers and seq/write support for tracing PID lists.

Important symbols/configuration: `trace_find_filtered_pid()`, `trace_ignore_this_task()`, `trace_filter_add_remove_task()`, seq helpers `trace_pid_start()/next()/show()`, and `trace_pid_write()`.

Dependencies: `trace.h` abstractions for `trace_pid_list`, parser helpers, and kernel PID/task types.

Integration role: used by tracing subsystems that maintain allow/deny PID filters, including propagation on fork and cleanup on exit, plus user-facing seq_file and write parsing support.

Risks: `trace_pid_write()` always rebuilds a new list for atomicity, but partial parse failure discards the whole update. Semantics of `filtered_pids` versus `filtered_no_pids` are asymmetric and easy to misread: allow-list absence means “trace all,” deny-list presence vetoes matching tasks.

Study notes: seq iteration encodes PID `0` by returning `pid + 1` so `NULL` can still terminate iteration; write input is newline/token based and clears the list when no PIDs are provided.

## `sources/bpf-next/kernel/trace/trace_preemptirq.c`
Purpose: emits preempt/IRQ toggle tracepoints and bridges those transitions into the irqsoff/preemptoff tracer callbacks.

Important symbols/configuration: the `trace(point, args)` macro handles RCU/idle differences across architectures; per-CPU `tracing_irq_cpu` suppresses redundant IRQ-off tracing; exported functions include `trace_hardirqs_on_prepare()`, `trace_hardirqs_on()`, `trace_hardirqs_off_finish()`, `trace_hardirqs_off()`, `trace_preempt_on()`, and `trace_preempt_off()`. Gated by `CONFIG_TRACE_IRQFLAGS` and `CONFIG_TRACE_PREEMPT_TOGGLE`.

Dependencies: `trace/events/preemptirq.h`, lockdep hardirq APIs, hardirq/NMI helpers, and tracer callbacks declared elsewhere (`tracer_hardirqs_on/off`, `tracer_preempt_on/off`).

Integration role: sits at the boundary between low-level IRQ/preempt state transitions and the trace subsystem, ensuring tracepoints and irqsoff-style latency tracers observe state changes with correct RCU/lockdep ordering.

Risks: ordering is subtle. The `_prepare`/`_finish` variants exist specifically for low-level entry paths where RCU and lockdep staging matter. NMI contexts are excluded on older architectures because the fallback path is not NMI-safe.

Study notes: `tracing_irq_cpu` tracks current traced IRQ-disabled state per CPU; the macroized tracepoint invocation can temporarily enter/exit RCU watching for idle tasks.

## `sources/bpf-next/kernel/trace/trace_printk.c`
Purpose: implements `trace_printk()`/`trace_bprintk()` storage, buffering, format export, module-format retention, and instance-specific printk support.

Important symbols/configuration: module format list `trace_bprintk_fmt_list`, global enable switch `trace_printk_enabled`, entry points `__trace_bprintk()`, `__trace_printk()`, `trace_vbprintk()`, `trace_vprintk()`, `trace_array_printk()`, `trace_array_init_printk()`, and format-export seq ops for `printk_formats`. Per-CPU temporary buffering uses `trace_percpu_buffer` with nesting depth 4.

Dependencies: trace ring buffer APIs, module notifiers, seq_file/tracefs, security lockdown, string formatting helpers (`vbin_printf`, `vscnprintf`), and generic tracing globals like `printk_trace`.

Integration role: writes `TRACE_PRINT`, `TRACE_BPUTS`, and `TRACE_BPRINT` records into tracing buffers, exports address-to-format mappings for userspace decoders, retains module format strings across module lifecycle, and enables instance-local tracing printk output without polluting the global buffer.

Risks: explicitly debug-only; `trace_printk_init_buffers()` warns that extra memory means unsafe-for-production behavior. Binary trace-printk decoding is unsafe on boot-mapped buffers, so code falls back to plain text in that case. The temporary per-CPU buffers are lockless but limited by nesting depth.

Study notes: `printk_binsafe()` decides binary-vs-text path; module format addresses are stabilized by copying strings into owned memory; `trace_printk_init_buffers()` also expands trace buffers and may start cmdline recording immediately if called after boot.
