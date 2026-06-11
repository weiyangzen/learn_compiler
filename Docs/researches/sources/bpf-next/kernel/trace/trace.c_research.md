# Research: sources/bpf-next/kernel/trace/trace.c

Source group: `group-003946-02237e182bda`
Grouped report: `Docs/researches/groups/group-003946-02237e182bda_research.md`

## `sources/bpf-next/kernel/trace/trace.c`
- **Purpose:** Core implementation of the kernel tracing runtime around `ftrace`/`tracefs`. This file owns global and per-instance trace state, ring-buffer lifecycle, tracer registration/selection, trace file I/O (`trace`, `trace_pipe`, raw buffer access, `trace_marker`, options), boot-time tracing parameters, panic/oops dumping, and a large part of trace event formatting/iteration.

- **Important symbols and configuration:**
  - Global state: `global_trace`, `printk_trace`, `trace_types`, `ftrace_trace_arrays`, `tracing_disabled`, `trace_buf_size`, `tracing_thresh`, `tracing_buffer_mask`.
  - Trace instances/lifetime: `trace_array_get/put()`, `trace_array_get_by_name()`, `trace_array_destroy()`, autoremove helpers, `trace_array_create_systems()`.
  - Tracer management: `register_tracer()`, `tracing_set_tracer()`, `tracing_set_nop()`, `set_tracer_flag()`, `trace_set_options()`.
  - Ring buffer control: `tracing_on/off()`, `tracing_start/stop()`, `tracing_update_buffers()`, `tracing_resize_ring_buffer()`, reset helpers, per-CPU access locks.
  - Event emission/commit: `trace_event_buffer_lock_reserve()`, `trace_event_buffer_commit()`, `trace_function()`, `trace_buffer_unlock_commit_regs()`, stack/user-stack recording.
  - User interfaces: many `file_operations` tables for tracefs files; seq iteration via `tracer_seq_ops`; consuming pipe readers via `tracing_pipe_fops`; mmap/raw buffer readers via `tracing_buffers_fops`.
  - Boot params parsed with `__setup`: `ftrace=`, `ftrace_dump_on_oops`, `traceoff_on_warning`, `trace_instance=`, `trace_options=`, `trace_clock=`, `tp_printk`, `tp_printk_stop_on_boot`, `traceoff_after_boot`, `trace_buf_size=`, `tracing_thresh=`.
  - Major compile-time branches: `CONFIG_FTRACE_STARTUP_TEST`, `CONFIG_TRACER_SNAPSHOT`, `CONFIG_STACKTRACE`, `CONFIG_USER_STACKTRACE_SUPPORT`, `CONFIG_TRACE_EVAL_MAP_FILE`, `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_TRACER`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_TRACEFS_AUTOMOUNT_DEPRECATED`, `CONFIG_MMU`.

- **Dependencies visible here:**
  - Heavy coupling to the ring buffer API (`ring_buffer_*`), trace event core (`ftrace_find_event`, trigger/filter helpers, event file structures), tracefs/debugfs/sysctl, module notifier APIs, notifier chains for panic/die, and scheduler/IRQ/preemption state helpers.
  - Local headers `trace.h` and `trace_output.h` appear to provide trace-array structures, iterator helpers, event printers, snapshot helpers, and many utility APIs this file orchestrates.

- **Integration role:**
  - Acts as the central coordinator between low-level trace producers and user-facing tracefs controls.
  - Bridges multiple tracing modes: function tracing, trace events, trace markers, snapshots, persistent boot buffers, raw buffer consumers, and printk mirroring (`tracepoint_printk`).
  - Initializes tracing in phases: `early_trace_init()` allocates buffers and early event state; `trace_init()` enables boot instances; `tracer_init_tracefs()` exposes tracefs files; late init finalizes defaults and boot-only knobs.

- **Concurrency/lifetime model to study:**
  - Uses `trace_types_lock`, `event_mutex`, per-CPU mutexes/RW semaphores for buffer access, raw spinlocks around start/stop and snapshot-sensitive state, plus RCU for exporter lists, marker-copy lists, and module delta replacement.
  - Several APIs require strict context rules: `trace_user_fault_read()` requires preemption disabled; per-CPU buffered event fast path relies on per-CPU counters plus RCU; stack/user-stack capture has recursion guards and NMI restrictions.

- **Notable implementation details:**
  - Filtering optimization: `trace_buffered_event_enable()/disable()` allocates per-CPU temporary event storage to avoid expensive ring-buffer discard on filtered-out events.
  - Safety on event printing: `ignore_event()` and `trace_safe_str()` detect unsafe `%s` pointer dereferences from event payloads.
  - Persistent/boot buffers: `setup_trace_scratch()`, `trace_adjust_address()`, `update_last_data()` manage previous-boot address relocation and module text deltas for memory-mapped or copied buffers.
  - Export hook chain: `register_ftrace_export()` allows external consumers to receive function/event/marker records through RCU-managed linked lists and static keys.
  - Oops/panic support: `ftrace_dump()` and notifiers dump buffers early, optionally per instance or origin CPU.

- **Risks and edge cases visible in this file:**
  - Resize/order changes for main vs snapshot buffers have explicit “AARGH” failure paths that can force `tracing_disabled = 1`; partial resize rollback is fragile by design.
  - Instance destruction is reference-sensitive (`ref`, `trace_ref`, `free_on_close`) and mixes filesystem lifetime with tracing runtime lifetime; misuse can return `-EBUSY`/`-ENODEV`.
  - `trace_marker`/`trace_marker_raw` writes depend on a shared per-CPU user-copy buffer and strict preemption rules.
  - Printing path has multiple fallback formats and partial-line handling; oversized events can degrade to `[LINE TOO BIG]`.
  - Persistent buffer address adjustment depends on scratch metadata validation and module-name matching; corrupted metadata is zeroed/reset.

- **Study notes:**
  - Read this file as four subsystems: initialization/boot params, tracer/instance management, read/write interfaces, and data-path event emission.
  - Good anchor functions: `tracer_alloc_buffers()`, `register_tracer()`, `tracing_set_tracer()`, `__tracing_open()`, `tracing_read_pipe()`, `tracing_buffers_read()/splice_read()/mmap()`, `enable_instances()`, `ftrace_dump_one()`.
  - The tracefs file tables near the middle/end provide a practical map from user-visible files to kernel handlers.
