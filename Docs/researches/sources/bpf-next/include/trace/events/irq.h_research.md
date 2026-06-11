# Research: sources/bpf-next/include/trace/events/irq.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/irq.h`
- Purpose: traces hardirq handler entry/exit, softirq entry/exit/raise, and tasklet execution.
- Important symbols: exported softirq enums via `SOFTIRQ_NAME_LIST`, `irq_handler_entry/exit`, `softirq` event class, and `tasklet` event class.
- Dependencies/integration: depends on `struct irqaction`, `tasklet_struct`, and softirq vector numbering. Risk/study note: hardirq exit only reports handled/unhandled boolean derived from `ret`; richer handler-specific semantics are outside the trace schema.
