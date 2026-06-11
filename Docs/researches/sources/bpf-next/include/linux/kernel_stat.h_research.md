# Research: sources/bpf-next/include/linux/kernel_stat.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kernel_stat.h`
- Purpose: per-CPU kernel statistics definitions and accounting helpers for CPU time, interrupts, softirqs, and context switches.
- Important symbols:
  - enums/structs: `enum cpu_usage_stat`, `struct kernel_cpustat`, `struct kernel_stat`.
  - per-cpu exports: `kstat`, `kernel_cpustat`, `kstat_this_cpu`, `kcpustat_cpu()`.
  - helpers: `kstat_incr_softirqs_this_cpu()`, `kstat_cpu_softirqs_sum()`, `kcpustat_field()`, `account_*_time()`.
- Dependencies: percpu, SMP, scheduler, interrupts, vtime, arch IRQ definitions.
- Integration role: shared accounting substrate for `/proc/stat`, scheduler time accounting, irq statistics, and performance tooling.
- Risks: comments note some accessors only make sense with preemption disabled; using raw per-cpu pointers outside that context is unsafe.
- Study notes: virtualization-aware accounting swaps implementations under `CONFIG_VIRT_CPU_ACCOUNTING_*`.
