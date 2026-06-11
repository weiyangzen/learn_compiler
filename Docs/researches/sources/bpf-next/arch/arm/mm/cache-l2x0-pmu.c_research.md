# Research: sources/bpf-next/arch/arm/mm/cache-l2x0-pmu.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-l2x0-pmu.c`
Perf PMU driver for L220/PL310 event counters, implemented as a polling PMU with two counters and no interrupt handling. Important symbols are `PMU_NR_COUNTERS`, `events[]`, `l2x0_pmu_poll()` using an `hrtimer`, sysfs event attributes, CPU hotplug migration via `perf_pmu_migrate_context()`, and `l2x0_pmu_register()` which defers final registration until `device_initcall`. It integrates with the main L2X0 controller via saved `l2x0_base` and suspend/resume hooks called from `cache-l2x0.c`. Risks/study notes: counters saturate at `0xffffffff` rather than wrap, so accuracy depends on polling cadence; grouping is constrained to two hardware counters and system-wide CPU-bound usage only.
