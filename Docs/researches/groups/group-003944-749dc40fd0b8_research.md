## `sources/bpf-next/kernel/trace/preemptirq_delay_test.c`
- Purpose: self-test module for latency tracers; creates controlled IRQ-disabled or preemption-disabled stalls and optionally exposes a sysfs trigger to rerun the test.
- Important configuration: module params `delay` (microseconds), `test_mode` (`irq`, `preempt`, `alternate`), `burst_size`, and `cpu_affinity`. Init also runs one test automatically before creating sysfs.
- Key symbols: `busy_wait()` spins on `trace_clock_local()` until `delay * 1000` ns elapses; `irqoff_test()` and `preemptoff_test()` wrap that wait inside `local_irq_save/restore` or `preempt_disable/enable`; `DECLARE_TESTFN()` emits 10 distinct wrappers to generate distinct backtraces.
- Integration role: `preemptirq_delay_run()` is the kthread body, optionally pins itself with `set_cpus_allowed_ptr()`, runs up to `MIN(burst_size, NR_TEST_FUNCS)` test functions, signals `done`, then idles until `kthread_stop()`. Sysfs attribute `trigger` calls `preemptirq_run_test()`.
- Dependencies: tracing clock, kthreads, completions, sysfs/kobject API, CPU mask helpers, preemption/IRQ primitives.
- Risks/study notes: `execute_preemptirqtest()` silently ignores unknown `test_mode`; busy-spin under IRQ/preempt disable intentionally perturbs the system; `cpu_affinity` failure only logs; the 10 wrappers exist purely to diversify trace signatures.

## `sources/bpf-next/kernel/trace/remote_test.c`
- Purpose: test module for the trace-remote interface; registers a remote tracing backend named `"test"` and backs it with per-CPU `simple_ring_buffer` instances.
- Important symbols: per-CPU `simple_rbs`, global `remote_test_buffer_desc`, mutex `simple_rbs_lock`, and callback table `trace_remote_callbacks`.
- Load/unload path: `remote_test_load()` allocates a `trace_buffer_desc`, asks `trace_remote_alloc_buffer()` to describe per-CPU pages, then builds a `simple_ring_buffer` per CPU via `remote_test_load_simple_rb()`. `remote_test_unload()` tears those down and frees the trace buffer description.
- Runtime operations: `remote_test_enable_tracing()`, `remote_test_swap_reader_page()`, `remote_test_reset()`, and `remote_test_enable_event()` adapt trace-remote control operations to the simple ring buffer backend. `remote_test_init_tracefs()` creates a tracefs write-only file `write_event`.
- Event injection: `write_event_write()` parses an integer from userspace, checks `remote_event_selftest.enabled`, disables preemption to target the current CPU buffer, reserves a `remote_event_format_selftest`, fills `hdr.id` and payload `id`, then commits.
- Dependencies: `linux/simple_ring_buffer.h`, `linux/trace_remote.h`, tracefs, per-CPU APIs, generated remote-event definitions from `remote_test_events.h`.
- Risks/study notes: comments explicitly note load/unload vs `write_event` races; `remote_test_enable_event()` relies on the generated event’s `enabled` field and calls that “a bit racy”; unload error handling looks suspicious because `err_unload` iterates `remote_test_buffer_desc` before that global is assigned.

## `sources/bpf-next/kernel/trace/remote_test_events.h`
- Purpose: declares the single remote event used by the self-test backend.
- Important symbols: `REMOTE_TEST_EVENT_ID` is fixed at `1`; `REMOTE_EVENT(selftest, ...)` defines event metadata and printable format.
- Event schema: payload contains one `u64 id` field, printed as `id=%llu`.
- Integration role: included through `define_remote_events.h` in `remote_test.c`, which generates `remote_event_selftest`, `REMOTE_TEST_EVENT_ID`, and the packed event struct used for buffer writes.
- Study notes: this file is pure event-definition DSL; the generated symbols are central to `remote_test_enable_event()` and `write_event_write()`.

## `sources/bpf-next/kernel/trace/rethook.c`
- Purpose: core return-hook infrastructure using a per-task linked “shadow stack” of `rethook_node` objects and RCU-safe lifetime management.
- Important symbols: `rethook_alloc()`, `rethook_stop()`, `rethook_free()`, `rethook_try_get()`, `rethook_hook()`, `rethook_recycle()`, `rethook_find_ret_addr()`, and `rethook_trampoline_handler()`.
- Lifetime model: `struct rethook` owns an `objpool`; `rethook_alloc()` preallocates nodes and stores `data` plus an RCU-protected handler pointer. `rethook_stop()` nulls the handler so new acquisitions stop; `rethook_free()` defers pool destruction via `call_rcu()`.
- Hook flow: callers disable preemption, `rethook_try_get()` pops a free node if the hook is active and RCU is watching, `rethook_hook()` asks the arch layer to rewrite the return path and pushes the node onto `current->rethooks`.
- Return path: `rethook_trampoline_handler()` finds the original return address, restores `regs->ip`, runs handlers for all nodes matching the current frame, fixes architecture-specific stack state, unlinks the used nodes, and recycles them.
- Task cleanup: `rethook_flush_task()` drains leftover hooks from a dead task and recycles them so unfinished probed calls do not leak resources.
- Dependencies: RCU, lockless linked lists (`llist`), objpool, kprobe/no-probe annotations, arch hooks (`arch_rethook_prepare`, `arch_rethook_trampoline`, `arch_rethook_fixup_return`).
- Risks/study notes: correctness depends on frame matching and task execution state; `rethook_find_ret_addr()` only supports `current` or non-running tasks; trampoline failure is fatal (`BUG_ON(1)`), showing this is deep tracing/probing infrastructure.

## `sources/bpf-next/kernel/trace/ring_buffer.c`
- Purpose: main tracing ring buffer implementation for the kernel, covering per-CPU producer/consumer buffers, iterator reads, resizing, mmap/range/remote backends, overwrite mode, and self-test hooks.
- Core data structures: `trace_buffer` is the top-level buffer object; `ring_buffer_per_cpu` holds per-CPU state; `buffer_page` wraps a sub-buffer page plus list linkage and counters; `ring_buffer_meta`/`ring_buffer_cpu_meta` describe persistent mapped/range metadata; `ring_buffer_iter` supports non-consuming reads.
- Event encoding: events use compact headers with `type_len`, `time_delta`, and optional `TIME_EXTEND`/`TIME_STAMP` records. Helpers like `rb_event_length()`, `ring_buffer_event_length()`, `ring_buffer_event_data()`, and `ring_buffer_event_time_stamp()` decode size and timestamp semantics.
- Write path: `ring_buffer_lock_reserve()` disables preemption, blocks recursion via `trace_recursive_lock()`, and reserves space through `rb_reserve_next_event()`. `__rb_reserve_next()` manages timestamps, nested writers, page rollover, overwrite/drop policy, and padding. Commit/discard paths are `ring_buffer_unlock_commit()` and `ring_buffer_discard_commit()`.
- Read path: `ring_buffer_peek()` / `ring_buffer_consume()` perform consuming reads with reader-page swapping; `ring_buffer_read_start()` / iterator helpers provide non-consuming traversal; `ring_buffer_read_page()` supports page-granular extraction and annotates missed events with `RB_MISSED_*` flags.
- Memory/layout variants: `alloc_buffer()` supports normal allocation, preallocated address ranges (`__ring_buffer_alloc_range()` with persistent boot metadata), and remote read-only buffers (`__ring_buffer_alloc_remote()`). `ring_buffer_map()` / `ring_buffer_unmap()` expose user mappings via a meta page and stable sub-buffer IDs.
- Control/maintenance: APIs include resize (`ring_buffer_resize()`), sub-buffer order change, reset, enable/disable recording globally or per CPU, overwrite mode toggling, wakeup/poll support, CPU hotplug preparation, and stats queries (`entries`, `overruns`, bytes, oldest timestamp, etc.).
- Concurrency model: heavily relies on per-CPU ownership, preemption disabling, raw spinlocks for readers, atomic/local counters, cmpxchg-tagged list pointers for head-page movement, RCU synchronization during reset/disable, and irq_work wakeups for waiters.
- Dependencies: tracing clocks, sched/isolation helpers, irq_work, cpuhp, VM/mmap support, cache flush helpers, remote trace descriptors, and many architecture-specific atomics/spin primitives.
- Risks/study notes: this file is highly stateful and lockless in hot paths; the hardest areas are page-head flag protocol (`RB_PAGE_*`), timestamp recovery during nested interrupts, reader-page swaps racing writers, and resize/mmap/remote special cases. The startup self-test under `CONFIG_RING_BUFFER_STARTUP_TEST` is useful for understanding invariants and expected accounting.

## `sources/bpf-next/kernel/trace/ring_buffer_benchmark.c`
- Purpose: loadable benchmark/test module that stress-writes to a trace ring buffer and optionally runs a concurrent consumer, reporting throughput and corruption signals via `trace_printk()`.
- Important configuration: module params `disable_reader`, `write_iteration`, producer/consumer nice levels, and FIFO scheduling modes. Runtime constants: `RUN_TIME=10s`, `SLEEP_TIME=10s`, `wakeup_interval`.
- Producer path: `ring_buffer_producer()` repeatedly reserves 10-byte events, writes the current CPU ID, counts `hit` vs `missed`, periodically wakes the consumer, and summarizes entries, overruns, and throughput in events/ns.
- Consumer path: alternates between event-by-event reads (`read_event()`) and page reads (`read_page()`), validating that payload CPU IDs match expectations and checking page-level event parsing logic.
- Threading: `ring_buffer_producer_thread()` resets the buffer each cycle, coordinates startup with `read_start`, runs the benchmark, then sleeps. `ring_buffer_consumer_thread()` loops calling `ring_buffer_consumer()` until stop/error. Completions `read_start` and `read_done` coordinate shutdown.
- Dependencies: ring buffer public API, kernel threads, scheduling policy helpers (`sched_set_fifo`, `sched_set_fifo_low`, `set_user_nice`), `ktime`.
- Risks/study notes: `TEST_ERROR()` turns any corruption into a single WARN and sticky failure; `read_page()` manually decodes raw page contents and is useful as a reference for on-page event layout; benchmark results are sensitive to scheduler policy and whether the reader is enabled.

## `sources/bpf-next/kernel/trace/rpm-traces.c`
- Purpose: instantiates and exports runtime power-management tracepoints defined in `trace/events/rpm.h`.
- Important symbols: `CREATE_TRACE_POINTS` before including the trace header, then `EXPORT_TRACEPOINT_SYMBOL_GPL()` for `rpm_return_int`, `rpm_idle`, `rpm_suspend`, and `rpm_resume`.
- Integration role: provides the concrete tracepoint definitions and exports them to GPL modules that want to hook RPM tracing events.
- Dependencies: trace event generation infrastructure plus headers for workqueues, scheduling, and USB types that the trace event definitions may rely on.
- Study notes: this file has no runtime logic; it exists to satisfy the tracepoint-definition pattern used throughout the kernel.

## `sources/bpf-next/kernel/trace/rv/Kconfig`
- Purpose: Kconfig entry point for runtime verification (RV) infrastructure and monitor/reactor selection.
- Important configuration: `menuconfig RV` enables the subsystem and selects `TRACING`; `RV_PER_TASK_MONITORS` bounds simultaneous per-task monitors from 1 to 8, default 2.
- Event/monitor plumbing: several hidden bool symbols (`RV_MON_EVENTS`, `RV_MON_MAINTENANCE_EVENTS`, `DA_MON_EVENTS_*`, `LTL_MON_EVENTS_ID`, `RV_LTL_MONITOR`, `RV_HA_MONITOR`, etc.) appear to control generated monitor/event families and dependency propagation.
- Integration role: sources a large set of monitor sub-Kconfigs grouped by domain (`sched`, `rtapp`, `deadline`, etc.), then exposes reactor options.
- Reactor configuration: `RV_REACTORS` defaults on under `RV`; `RV_REACT_PRINTK` and `RV_REACT_PANIC` also default on and describe exception-handling behavior.
- Risks/study notes: monitor discovery is decentralized via many `source` lines; adding a monitor requires wiring both Kconfig and Makefile. The help text points to runtime-verification documentation as the canonical behavioral reference.

## `sources/bpf-next/kernel/trace/rv/Makefile`
- Purpose: build manifest for the runtime verification subsystem and its monitor/reactor modules.
- Important configuration mapping: `obj-$(CONFIG_RV) += rv.o` is the core; each `CONFIG_RV_MON_*` selects a corresponding monitor object under `monitors/...`; reactor objects are gated by `CONFIG_RV_REACTORS`, `CONFIG_RV_REACT_PRINTK`, and `CONFIG_RV_REACT_PANIC`.
- Build detail: `ccflags-y += -I $(src)` is explicitly needed for trace events.
- Integration role: central place where newly added monitors must be registered for compilation, matching the “Add new monitors here” comments in both Makefile and Kconfig.
- Study notes: this file confirms that many monitors are built as separate module/object groupings rather than one monolith.

## `sources/bpf-next/kernel/trace/rv/monitors/deadline/Kconfig`
- Purpose: enables the deadline-monitor bundle under the RV subsystem.
- Important configuration: `config RV_MON_DEADLINE`, depends on `RV`, is user-visible as `"deadline monitor"`.
- Help text: describes it as a collection of monitors checking deadline scheduler/server behavior and points to `Documentation/trace/rv/monitor_deadline.rst`.
- Integration role: this symbol is consumed by `rv/Makefile` to build `monitors/deadline/deadline.o`.
- Study notes: this Kconfig only gates the container monitor; individual deadline-related specifications may live in other source files not shown here.

## `sources/bpf-next/kernel/trace/rv/monitors/deadline/deadline.c`
- Purpose: registers a top-level RV monitor named `"deadline"` that groups several deadline scheduler specifications.
- Important symbols: global `struct rv_monitor rv_deadline`; exported-use global `struct sched_class *rv_ext_sched_class`; init/exit functions `register_deadline()` and `unregister_deadline()`.
- Behavior: the monitor itself has metadata only; `.enable`, `.disable`, and `.reset` are all `NULL`, and `.enabled` starts at 0. Init registers it with `rv_register_monitor(&rv_deadline, NULL)`.
- Integration with scheduler internals: if `CONFIG_SCHED_CLASS_EXT` is enabled, init resolves `ext_sched_class` dynamically via `kallsyms_lookup_name()` and stores it in `rv_ext_sched_class` for other monitors.
- Dependencies: RV core API (`linux/rv.h`), kallsyms, scheduler class types from included headers and local `"deadline.h"`.
- Risks/study notes: use of `kallsyms_lookup_name()` implies dependence on symbol availability and naming; failure is non-fatal but logged, so some sub-monitors may degrade silently except for the warning.
