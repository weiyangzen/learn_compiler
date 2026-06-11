# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_noc_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_noc_pmu.c`
Implements a HiSilicon NoC PMU on top of the common framework, but unlike most siblings it does not use interrupts and instead treats overflow status as readable state. Important symbols are the compact per-counter event-control register (`type`, `channel`, `enable`), global trace-tag enable in `NOC_PMU_GLOBAL_CTRL`, and config extractors `ch` and `tt_en` exposed via sysfs. Dependencies are the shared uncore framework, ACPI/property topology, platform MMIO, and dynamically allocated CPU hotplug state with devm cleanup. Integration role: probe fills generic HiSilicon metadata, registers hotplug and perf PMU, and names the device from `scl/index/sub` topology. Risks/study notes: tracetag filtering is global to the PMU, so `hisi_noc_pmu_get_event_idx()` rejects new events whose `tt_en` setting conflicts with already scheduled events; channel `0` resets counters, so the driver substitutes `NOC_PMU_CH_DEFAULT` unless explicitly configured otherwise.
