# Research: sources/bpf-next/include/trace/events/preemptirq.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/preemptirq.h`
Purpose: conditionally traces IRQ enable/disable and preempt enable/disable transitions. Important symbols/configuration: everything is gated first by `CONFIG_PREEMPTIRQ_TRACEPOINTS`, then `CONFIG_TRACE_IRQFLAGS` or `CONFIG_TRACE_PREEMPT_TOGGLE`; `preemptirq_template` stores caller and parent instruction pointers as 32-bit offsets from `_stext` rather than absolute addresses. Dependencies: `linux/ktime.h`, `linux/tracepoint.h`, `linux/string.h`, and `asm/sections.h`. Integration role: low-overhead preemption/IRQ toggling instrumentation with no-op macro fallbacks when disabled. Risks/study notes: absent configs compile the trace calls away entirely, and the offset scheme assumes symbol addresses remain representable relative to `_stext`.
