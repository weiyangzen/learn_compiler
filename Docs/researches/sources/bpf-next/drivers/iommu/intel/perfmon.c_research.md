# Research: sources/bpf-next/drivers/iommu/intel/perfmon.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/perfmon.c`
Purpose: Exposes Intel IOMMU hardware performance monitoring units to Linux `perf`, including event enumeration, filtering, counter allocation, overflow IRQ handling, and PMU registration.

Important symbols/configuration: Sysfs attribute-generation macros `IOMMU_PMU_ATTR` and `IOMMU_PMU_EVENT_ATTR`, event config helpers, `iommu_pmu_event_init/add/del/start/stop/read()`, counter assignment in `iommu_pmu_assign_event()`, overflow processing in `iommu_pmu_counter_overflow()`, and lifecycle helpers `alloc_iommu_pmu()`, `iommu_pmu_register()/unregister()`.

Dependencies/integration/risks/study notes: Depends on VT-d perf capability registers, ECMD support, Linux perf PMU APIs, and DMAR IRQ allocation. Counter capability parsing is defensive and may clip usable counters if per-counter metadata is inconsistent. Risks center on runtime hardware errors being intentionally ignored by the perf interface, filter register programming correctness, and cleanup ordering around PMU registration and IRQ setup.
