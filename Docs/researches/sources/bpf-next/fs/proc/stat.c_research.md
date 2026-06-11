# Research: sources/bpf-next/fs/proc/stat.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/stat.c`
- Purpose: implements `/proc/stat`, including aggregate/per-CPU time accounting, IRQ totals, boot time, process counters, and softirq totals.
- Important symbols/config: `get_idle_time()`, `get_iowait_time()`, `show_all_irqs()`, `show_stat()`, `stat_open()`, `stat_proc_ops`. `arch_irq_stat_cpu()` / `arch_irq_stat()` are weak fallback macros.
- Dependencies/integration: pulls from `kernel_cpustat`, NO_HZ helpers, IRQ enumeration, time namespaces (`timens_sub_boottime`), and scheduler counters.
- Risks/study notes: values are snapshot-based and stitched from many counters. `stat_open()` pre-sizes the seq buffer using online CPU count plus IRQ count, which is a performance detail worth noting for large systems.
