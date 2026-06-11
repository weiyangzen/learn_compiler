# Research: sources/bpf-next/arch/loongarch/include/asm/cpu-features.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cpu-features.h`
Convenience predicates over runtime CPU capability structures. It maps `cpu_data[0]` option bits and ISA level into `cpu_has_*`, `cpu_opt()`, and address-width helpers like `cpu_vabits`/`cpu_pabits`. Integration is pervasive feature gating; a study note is that the file assumes CPU0 is a superset on SMP, and `cpu_has_pmp`/`cpu_has_perf` intentionally alias the same option bit.
