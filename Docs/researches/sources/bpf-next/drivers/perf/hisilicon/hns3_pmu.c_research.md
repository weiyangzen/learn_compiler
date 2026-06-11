# Research: sources/bpf-next/drivers/perf/hisilicon/hns3_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hns3_pmu.c`
- Purpose: PCI PMU driver for HNS3 iEP hardware, exporting bandwidth, packet-rate, latency, and interrupt-rate measurements through perf.
- Important symbols: the huge event catalog, `struct hns3_pmu_event_attr`, filter-mode support bits, `hns3_pmu_select_filter_mode()`, `hns3_pmu_config_filter()`, and the related-event sharing logic.
- Hardware model: one hardware event exposes two coupled counters (`counter` and `ext_counter`); bit 16 in the exposed perf event selects which half userspace reads, while `hns3_pmu_get_real_event()` ignores that bit so paired events can share hardware.
- Configuration surface: sysfs has `events/`, `filtermode/`, `format/`, `cpumask`, `identifier`, BDF range, and hardware clock frequency; `config1` can encode port, TC, BDF, queue, interrupt, and global filter selection.
- Dependencies: PCI BAR2 MMIO, MSI IRQs, queue-ID validation through hardware request registers, CPU hotplug, and perf core APIs.
- Integration role: this is a self-contained PMU implementation, not built on the HiSilicon uncore framework; probe enables the PCI device, maps BAR2, allocates MSI, registers hotplug ownership, then registers the PMU.
- Risk: filter selection is subtle and encoded through `hwc->addr_filters` as a raw pointer to a static mode byte; it works, but it is non-obvious and easy to misuse in later edits.
- Risk: related-event sharing only happens within a perf group; the same underlying hardware event requested outside a group consumes another hardware slot even though the hardware counters are paired.
- Study notes: read `hns3_pmu_event_init()` together with `hns3_pmu_add()`; the init path precomputes filter mode and may temporarily use a hardware index for queue validation before final scheduling.
