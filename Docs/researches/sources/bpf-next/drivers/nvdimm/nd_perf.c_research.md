# Research: sources/bpf-next/drivers/nvdimm/nd_perf.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/nd_perf.c`
- Purpose: generic perf PMU support for NVDIMM devices; exposes fixed event IDs via sysfs and registers/unregisters a `struct nvdimm_pmu` with perf.
- Important symbols/config: `EVENT(...)` codes, `NVDIMM_EVENT_ATTR(...)`, `nvdimm_pmu_events_group`, `nvdimm_pmu_format_group`, `register_nvdimm_pmu()`, `unregister_nvdimm_pmu()`. The `event` format is `config:0-4`.
- Dependencies/integration: depends on libnvdimm-provided `struct nvdimm_pmu`, perf PMU APIs, sysfs attribute groups, CPU hotplug APIs, NUMA/cpumask helpers. Registration wires platform device state into the PMU and adds a dynamic `cpumask` sysfs group.
- Risks/study notes: hotplug migration logic chooses a replacement CPU from arch mask or NUMA node; if no valid CPU exists `nd_pmu->cpu` can end up invalid until an online callback repairs it. Cleanup is manual for dynamically allocated attr groups, so lifetime/order in error paths is important.
