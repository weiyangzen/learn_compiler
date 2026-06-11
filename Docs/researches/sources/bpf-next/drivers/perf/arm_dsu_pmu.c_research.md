# Research: sources/bpf-next/drivers/perf/arm_dsu_pmu.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_dsu_pmu.c`
- Purpose: perf PMU driver for Arm DynamIQ Shared Unit cluster PMUs, exposing shared cluster counters and optional cycle counter to perf as an uncore PMU.
- Important symbols/configuration: `struct dsu_pmu`, `struct dsu_hw_events`; fixed common events in sysfs with runtime visibility from `cpmceid_bitmap`; low-level register access is delegated to arch helpers in `<asm/arm_dsu_pmu.h>`; PMCR capability probing in `dsu_pmu_probe_pmu()` determines counter count, counter width, and PMCCNTR presence.
- Dependencies/integration: OF or ACPI used to associate CPUs with a DSU; perf uncore callbacks; CPU hotplug tracks an active owner CPU and migrates perf context/IRQ affinity; IRQ overflow uses DSU-specific overflow bitmap helpers.
- Risks/constraints: direct register accesses require execution on a CPU associated with the DSU and are guarded by `pmu_lock`; grouping is limited only by available counters but branch-stack events and sampling are rejected; hardware quirks are probed by destructive writes to counter registers during init; cycle counter may not exist on newer DSUs.
- Study notes: unlike MMIO uncore PMUs, this one uses system-register style access helpers and a cluster CPU ownership model. The most important concepts are active-vs-associated CPUs and the runtime capability probe that shapes event width/availability.
