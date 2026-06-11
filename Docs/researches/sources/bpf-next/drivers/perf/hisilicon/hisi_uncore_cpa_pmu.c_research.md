# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_cpa_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_cpa_pmu.c`
Specializes the shared HiSilicon uncore framework for the CPA block. It mostly supplies register offsets, counter read/write helpers, event-type packing into `CPA_EVENT_TYPE0/1`, PM enable/disable hooks via `CPA_CFG_REG`, and small sysfs `format/events` tables before delegating generic perf behavior to `hisi_pmu_init()` and shared `hisi_uncore_*` callbacks. Dependencies are the common `hisi_uncore_pmu.h` framework, ACPI matching, platform MMIO/IRQ, and CPU hotplug. Integration role: probe initializes topology/resource data, disables CPA power management before registering perf, and restores PM on remove/failure. Study note: this file is a good template for how the HiSilicon framework expects per-block ops tables to be filled.
