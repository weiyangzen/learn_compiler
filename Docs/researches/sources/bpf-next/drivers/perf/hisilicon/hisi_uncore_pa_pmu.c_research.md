# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pa_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pa_pmu.c`
- Purpose: HiSilicon Protocol Adapter uncore PMU driver built on the shared `hisi_uncore_pmu` framework; exposes 8 64-bit counters, IRQ overflow handling, and optional packet filters.
- Important symbols: `PA_*` MMIO offsets, `PA_NR_COUNTERS`, `PA_EVTYPE_MASK`, `struct hisi_pa_pmu_int_regs`, and the filter helpers around `tgtid`, `srcid`, and `tracetag`.
- Configuration surface: sysfs `format/` encodes `event` in `config` and filter fields in `config1`; sysfs `events/` differs by matched device variant (`h32pa_v2`, `h32pa_v3`, `h60pa`).
- Dependencies: relies heavily on [`hisi_uncore_pmu.c`](sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.c) for perf core integration, IRQ setup, CPU hotplug ownership, and topology parsing; hardware variant data comes from ACPI match data and `dev_info->private`.
- Integration role: probe initializes topology (`sicl_id`, `index_id` required), maps registers, selects variant-specific attribute groups/interrupt layout, then registers a perf PMU with a topology-derived name like `hisi_sicl%d_pa%d`.
- Risk: filter programming is global register state, not per-counter state; enabling or clearing a filter for one event can affect another simultaneously active event.
- Risk: this file depends on `HISI_PMU_EVENT_ATTR_EXTRACTOR(...)`, and the macro in the header reads `event->attr.config` unconditionally, so these `config1` filters appear to decode from the wrong field.
- Study notes: `hisi_uncore_pa_ops` is the central wiring point; `hisi_pa_pmu_dev_probe()` shows the minimum fields each concrete HiSilicon PMU must populate before calling `hisi_pmu_init()`.
