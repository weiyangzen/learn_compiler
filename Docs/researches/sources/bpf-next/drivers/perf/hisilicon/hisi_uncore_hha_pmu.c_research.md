# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_hha_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_hha_pmu.c`
Specializes the common HiSilicon uncore PMU core for HHA, adding optional filter programming through `config1` fields for source-ID, trace-tag, and data-source-socket filtering on newer hardware. Core symbols are `HHA_SRCID_CTRL`, `HHA_DATSRC_CTRL`, event-type packing into `HHA_EVENT_TYPE0+`, and version-based split between v1/v2 event tables, format fields, counter widths, and counter counts. Dependencies are ACPI, MMIO/IRQ, CPU hotplug, and the shared uncore framework. Integration role: derive topology/UID, initialize hardware resources, select version-specific metadata, then hand off to generic perf registration. Risks/study notes: filter state is block-global rather than obviously per-counter, so concurrent filtered events may interact through shared control registers; older BIOSes may expose `_UID` instead of the preferred topology property, and the driver supports both.
