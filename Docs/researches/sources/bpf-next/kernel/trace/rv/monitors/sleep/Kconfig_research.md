# Research: sources/bpf-next/kernel/trace/rv/monitors/sleep/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/Kconfig`
Purpose/integration: enables the `sleep` monitor under `rtapp`, checking RT tasks do not sleep in latency-harmful ways.  
Symbols/config/deps: depends on `RV`, `HAVE_SYSCALL_TRACEPOINTS`, `RV_MON_RTAPP`; selects `RV_LTL_MONITOR`, `TRACE_IRQFLAGS`, and `LTL_MON_EVENTS_ID`; defaults `y`.  
Risks/study notes: `TRACE_IRQFLAGS` selection is explicitly called out as having performance cost, so this monitor is more intrusive than `pagefault`.
