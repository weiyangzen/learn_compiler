# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_sllc_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_sllc_pmu.c`
- Purpose: HiSilicon SLLC uncore PMU driver for v2/v3 hardware, again layered on the generic `hisi_uncore_pmu` framework.
- Important symbols: `struct hisi_sllc_pmu_regs` abstracts register layout differences; filter helpers manage `tgtid_min/max`, `srcid_cmd/msk`, and `tracetag_en`.
- Configuration surface: one shared `format/` group plus event lists for v2/v3; both versions expose 8 counters and 64-bit counter width.
- Dependencies: ACPI match data selects `private` register tables; generic framework supplies IRQ registration, hotplug ownership, perf ops, and topology parsing.
- Integration role: probe requires `sccl_id` and `index_id`, maps MMIO, reads version, installs generic ops, and registers a PMU named `hisi_sccl%d_sllc%d`.
- Risk: filter enable bits live in shared control registers, so concurrent events with different filter requirements can overwrite each other.
- Risk: same extractor-macro issue from the header likely breaks every `config1` filter field in this driver.
- Study notes: `hisi_sllc_pmu_write_evtype()` shows the standard HiSilicon pattern of packing four 8-bit selectors per register; `hisi_sllc_v2_pmu_regs` vs `hisi_sllc_v3_pmu_regs` are the main hardware delta.
