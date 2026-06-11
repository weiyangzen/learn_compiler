# Research: sources/bpf-next/drivers/perf/alibaba_uncore_drw_pmu.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/alibaba_uncore_drw_pmu.c`
Purpose: perf PMU driver for Alibaba DDR Sub-System Driveway uncore counters.

Important symbols/configuration: `struct ali_drw_pmu` tracks MMIO base, IRQ association, active events, event IDs, and a 16-bit `used_mask`; event IDs are exposed through `events/` sysfs attributes and parsed from `attr.config[7:0]`; counters live at `ALI_DRW_PMU_COMMON_COUNTERn`, cycle counting is a special event `0x80`; overflow IRQs are shared/tracked via global `ali_drw_pmu_irq` objects with refcounting and CPU-hotplug migration. PMU callbacks implement non-sampling, CPU-bound, mostly single-event semantics, with `PERF_PMU_CAP_NO_EXCLUDE`.

Dependencies: ACPI match IDs (`BABA5000`, legacy `ARMHD700`), perf core, CPU hotplug, IRQ affinity, MMIO register access, RCU/list/refcount infrastructure.

Integration role: registers a platform PMU named from the physical base (`ali_drw_<pa>>12`), shares IRQ handling across multiple PMU instances on the same interrupt, and exposes event/format/cpumask/identifier sysfs groups.

Risks: comments note an undesirable shared-IRQ situation with MPAM error IRQs; global lists plus RCU/mutex/refcount coordination are nontrivial; `event_init()` effectively disallows useful hardware grouping beyond one non-software event; cycle versus common-counter paths behave differently and need careful testing.

Study notes: the critical flow is `event_init/add/start` plus `ali_drw_pmu_isr()`. The driver disables all active counters during ISR servicing, updates overflowed events, then reenables non-stopped ones.
