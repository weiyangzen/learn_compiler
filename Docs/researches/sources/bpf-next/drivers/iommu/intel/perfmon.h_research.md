# Research: sources/bpf-next/drivers/iommu/intel/perfmon.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/perfmon.h`
Purpose: Register layout and capability macros for Intel IOMMU PerfMon, plus `CONFIG_INTEL_IOMMU_PERF_EVENTS` stubs.

Important symbols/configuration: Filter bits `IOMMU_PMU_FILTER_*`, config offsets like `IOMMU_PMU_CFG_OFFSET`, counter capability accessors `iommu_cntrcap_*`, event encoding helpers `iommu_event_select()`/`iommu_event_group()`, and PMU lifecycle prototypes.

Dependencies/integration/risks/study notes: Pure interface/macro layer consumed by `perfmon.c`. Hardware layout constants are critical because all sysfs/perf event programming derives from them. Best used as a decoding reference while reading `alloc_iommu_pmu()` and filter programming.
