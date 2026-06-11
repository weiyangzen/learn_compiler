# Research: sources/bpf-next/include/trace/events/nmi.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/nmi.h`
Purpose: defines one tracepoint for NMI handler execution latency and handled status. Important symbols/configuration: `nmi_handler` records handler symbol pointer, `delta_ns`, and `handled`; `TP_printk("%ps() ...")` resolves the callback symbol for human-readable traces. Dependencies: `linux/ktime.h` and `linux/tracepoint.h`. Integration role: lightweight hook for debugging slow or unexpected NMI handling. Risks/study notes: only one event exists, so sequencing/context must come from surrounding trace streams; symbol exposure may matter for address-sensitive environments.
