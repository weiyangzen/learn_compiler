# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/perf_event.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/perf_event.c`
- PMU backend for SH7750-style performance counters with two hardware counters. It maps generic/cache perf events to raw PMCR codes and implements `read/enable/disable` hooks in `struct sh_pmu sh7750_pmu`.
- Dependencies are `register_sh_pmu()`, `boot_cpu_data.flags`, and MMIO PMCR/PMCTR registers. Study note: unsupported events are explicitly `-1`, so user-visible perf capability is intentionally sparse.
