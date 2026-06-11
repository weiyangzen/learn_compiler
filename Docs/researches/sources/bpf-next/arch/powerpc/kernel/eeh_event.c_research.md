# Research: sources/bpf-next/arch/powerpc/kernel/eeh_event.c

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/eeh_event.c`
- Purpose: moves EEH detection out of interrupt/exception context into a dedicated kernel thread (`eehd`) that serially processes queued EEH events.
- Important symbols: global queue state `eeh_eventlist`, `eeh_event_handler()`, `eeh_event_init()`, `__eeh_send_failure_event()`, `eeh_send_failure_event()`, and `eeh_remove_event()`.
- Configuration/dependencies: uses `kthread_run`, spinlock-protected list operations, completions, `CONFIG_STACKTRACE` stack capture, and the higher-level handlers `eeh_handle_normal_event()` / `eeh_handle_special_event()`.
- Integration role: `__eeh_send_failure_event()` marks a PE `EEH_PE_RECOVERING` before enqueueing, which protects PE lifetime while the event sits pending.
- Risks: single-threaded dispatch can serialize many failures; dropped allocation in interrupt context means recovery is skipped; `eeh_remove_event()` has subtle `force` semantics and skips isolated PE events unless forced to avoid losing meaningful failures.
- Study notes: `eeh_debugfs_no_recover` is a hard drop switch; events with `pe == NULL` mean “special” platform-wide error handling rather than a single PE.
