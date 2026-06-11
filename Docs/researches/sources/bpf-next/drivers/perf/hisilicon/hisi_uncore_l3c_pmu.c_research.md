# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_l3c_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_l3c_pmu.c`
Implements the most feature-rich HiSilicon uncore PMU in this subset: L3 cache PMUs with versioned event tables, optional per-event filters, and optional extension regions with separate MMIO/IRQ spaces that multiply total event capacity. Important symbols are extension routing via `ext` in `config`, `event->hw.event_base` indirection, filter helpers for request/core trace-tag and data-source selection, and version-specific metadata in `hisi_l3c_pmu_v1/v2/v3`. Dependencies are the shared uncore framework, ACPI/platform topology, multiple resources/IRQs for ext regions, and CPU hotplug with extra IRQ affinity migration for ext IRQs. Integration role: probe may expand `num_counters` beyond the base 8 if ext support exists, then generic perf code manages them via the provided ops. Risks/study notes: counter index space is virtualized across normal and ext ranges, so `idx` is not the hardware slot without `L3C_HW_IDX()`; trace-tag/data-source filtering relies on shared registers and careful cleanup; ext support changes both scheduling capacity and IRQ topology.
