# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_ddrc_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_ddrc_pmu.c`
Implements HiSilicon DDRC PMUs across three hardware register layouts using a `hisi_ddrc_pmu_regs` descriptor selected by ACPI match data. Key distinction is v1 fixed-purpose counters (`event_type` unimplemented, event code equals counter index) versus v2/v3 programmable counters with 48-bit counters and unified event/type/control registers. Dependencies are the shared HiSilicon uncore framework, ACPI topology properties (`hisilicon,ch-id`, `sub_id` for v2+), MMIO/IRQ, and CPU hotplug. Integration role is to bind descriptor data into the generic framework, choose version-specific sysfs `format/events`, name the PMU from topology, then register perf. Risks/study notes: hardware ABI differences are encoded in match-time static tables, so reading those tables is essential; counter width and interrupt register placement change across versions; v1’s fixed-counter mapping makes event scheduling semantics different from other uncore PMUs.
