# Research: sources/bpf-next/kernel/trace/trace_events.c

Source group: `group-003948-ee5c858589fa`
Grouped report: `Docs/researches/groups/group-003948-ee5c858589fa_research.md`

## `sources/bpf-next/kernel/trace/trace_events.c`
Core ftrace event lifecycle and tracefs plumbing for kernel trace events. This file owns global event state (`event_mutex`, `ftrace_events`, generic/common field lists, slab caches), registers event calls, materializes per-`trace_array` `trace_event_file` objects, and exposes the tracefs control surface (`available_events`, `set_event`, per-event `enable`/`filter`/`trigger`/`format`, subsystem `enable`/`filter`, PID filter files, header files).

Important symbols and configuration:
- Field metadata: `trace_define_field()`, `trace_define_field_ext()`, `trace_find_event_field()`, `trace_event_get_offsets()`, `trace_define_generic_fields()`, `trace_define_common_fields()`.
- Print safety validation: `test_event_printk()` parses `call->print_fmt` to reject unsafe `%p*` dereferences unless the pointer clearly resolves into event-owned data (`REC->...`, `__get_dynamic_array*`, sockaddr helpers). It also marks string fields needing runtime validation with `TRACE_EVENT_FL_TEST_STR`.
- Runtime recording: `trace_event_buffer_reserve()` reserves ring-buffer space and consults PID filters; `trace_event_reg()` binds/unbinds tracepoints and optional perf probes.
- Enable state machine: `__ftrace_event_enable_disable()` handles hard enable/disable, soft-disable reference counting (`sm_ref`), command/TGID side recording, and tracepoint registration. This is the key transition function for event state.
- PID filtering: `trace_event_follow_fork()`, sched-switch/wakeup probes, `event_pid_write()`, `__ftrace_clear_event_pids()` maintain per-CPU `ignore_pid` and RCU-protected allow/deny PID lists.
- Tracefs integration: seq/file ops for listing enabled events, active filters, active triggers, event format rendering, subsystem controls, and `eventfs_create_*()` directory creation.
- Dynamic/module paths: `trace_add_event_call()`, `trace_remove_event_call()`, `trace_module_add_events()`, `trace_module_remove_events()`, module-load cache (`cache_mod()`), and `module_strings` for freeing rewritten field-type strings on module unload.
- Boot/init paths: boot params `trace_event=` and `trace_trigger=`, early descriptors via `__trace_early_add_events()`, two-phase `early_enable_events()` for syscall tracepoints, and init entry points `trace_event_init()`, `event_trace_init()`. Optional startup tests are gated by `CONFIG_EVENT_TRACE_STARTUP_TEST`; dynamic-ftrace-triggered event toggles are gated by `CONFIG_DYNAMIC_FTRACE`.

Dependencies and integration role:
- Depends on ring buffer/tracing core, eventfs/tracefs, tracepoint registration, scheduler tracepoints, perf hooks, RCU, module notifier hooks, and filter/trigger helpers from adjacent tracing code.
- Serves as the glue between statically or dynamically registered `trace_event_call` definitions and user/kernel control paths that enable, filter, trigger, format, or remove those events.

Risks and study notes:
- Concurrency is central: `event_mutex`, `trace_types_lock`, `trace_event_sem`, RCU pointer swaps, and `tracepoint_synchronize_unregister()` all protect different lifetimes; bugs here become UAF or stale-pointer issues.
- `test_event_printk()` is heuristic, not a proof of safety; it catches common bad `%p*` uses but intentionally is not a full parser.
- Soft-disable mode is subtle: an event can stay registered while logically disabled, so callers must distinguish `EVENT_FILE_FL_ENABLED` from `EVENT_FILE_FL_SOFT_DISABLED`.
- Early-boot enablement is special for syscall events because refcount-driven registration must hit zero before re-enable; the explicit disable-all then enable-all pass is there to avoid a latent “enabled but inert” state.
