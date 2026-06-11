# Research: sources/bpf-next/include/trace/events/osnoise.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/osnoise.h`
Purpose: defines trace ABI for OS noise and optional timer-latency sampling, plus per-source interference events. Important symbols/configuration: the header defines `struct osnoise_sample` and, under `CONFIG_TIMERLAT_TRACER`, `struct timerlat_sample`; events include aggregate sample summaries plus `thread_noise`, `softirq_noise`, `irq_noise`, `nmi_noise`, and `sample_threshold`. Dependencies: `linux/tracepoint.h`, task structs, and helper formatters like `show_softirq_name()` and `__print_ns_*`. Integration role: shared trace contract between osnoise/timerlat producers and trace consumers. Risks/study notes: event availability changes with `CONFIG_TIMERLAT_TRACER`, timestamp formatting is only in `TP_printk`, and the struct definitions here are part of the callsite-facing ABI.
