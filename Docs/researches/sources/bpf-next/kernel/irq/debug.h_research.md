# Research: sources/bpf-next/kernel/irq/debug.h

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/debug.h`
Tiny internal debugging aid: `print_irq_desc()` dumps an irq descriptor’s core pointers, counters, and selected status/istate flags under a ratelimit. It is used by bad-IRQ paths (`dummychip.c`, `handle.c`) and intentionally omits some state via placeholder `___PD`. Study note: this is diagnostic-only and reflects older naming like `status_use_accessors` alongside newer state accessors.
