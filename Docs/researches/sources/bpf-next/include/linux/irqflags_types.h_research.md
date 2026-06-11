# Research: sources/bpf-next/include/linux/irqflags_types.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqflags_types.h`
Purpose: defines per-task IRQ tracing event bookkeeping when `CONFIG_TRACE_IRQFLAGS` is enabled. Key symbol: `struct irqtrace_events`, which stores enable/disable IPs and event counters for hardirq and softirq transitions. Dependencies: none beyond config. Risks/study notes: tiny data-only header, but it underpins tracing/debug output elsewhere.
