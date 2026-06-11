# Research: sources/bpf-next/include/linux/cpumask.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpumask.h`
Primary CPU bitmap API: system masks (`possible/present/enabled/online/active/dying`), iteration macros, bit operations, parsing/printing helpers, allocators, and UP/SMP specializations. It underpins nearly all CPU topology and affinity code; study the distinction between `nr_cpu_ids`, `NR_CPUS`, and the “small/large/exact” mask sizes, because many helpers intentionally trade exactness for compile-time optimization and misuse can corrupt offstack masks or break hotplug assumptions.
