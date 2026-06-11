# Research: sources/bpf-next/drivers/perf/arm_v6_pmu.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_v6_pmu.c`
- Purpose: ARMv6 PMU backend for ARM1136/1176-class CPUs. It implements a small counter set with shared control register semantics and special disable behavior for configurable counters.
- Important symbols/config: `armv6_perf_map` and `armv6_perf_cache_map` define supported generic/cache events; PMCR bit macros encode reset, interrupt, overflow, and event-select fields; `armv6pmu_enable_event()`/`disable_event()` multiplex event types directly in PMCR, using `ARMV6_PERFCTR_NOP` to stop programmable counters.
- Dependencies/integration: fills generic `arm_pmu` callbacks and uses common helpers `armpmu_map_event()`, `armpmu_event_update()`, `armpmu_event_set_period()`; registered through OF compatibles `arm,arm1176-pmu` and `arm,arm1136-pmu` using `arm_pmu_device_probe()`.
- Risks/study notes: hardware cannot independently stop all counters, so the backend relies on counting a never-asserted ETM external signal for disable emulation; cycle counter disable is only “ignore interrupts and reset later”, not a true stop; backend assumes IRQ-context `irq_work_run()` is valid and explicitly notes NMI would break that assumption.
