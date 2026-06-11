# Research: sources/bpf-next/drivers/perf/thunderx2_pmu.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/thunderx2_pmu.c`
- Purpose: Cavium/Marvell ThunderX2 uncore PMU driver for socket-level L3C, DMC, and CCPI2 devices.
- Important symbols/config: `struct tx2_uncore_pmu` captures PMU type, node-local CPU owner, MMIO base, active counters, hrtimer, and function pointers for type-specific start/stop/base-init operations. L3C/DMC have 4 x 32-bit counters; CCPI2 has 8 x 64-bit counters.
- Counter behavior: L3C and DMC lack overflow interrupts, so active events are sampled every 2 seconds via hrtimer; CCPI2 uses 64-bit counters and needs no timer. Some counts are prorated (`TX2_PMU_L3_TILES`, `TX2_PMU_DMC_CHANNELS`) because only one interleave slice/channel is sampled in hardware.
- Perf integration: validates event type, no sampling/task mode, same-PMU groups, allocates counters from a bitmap, starts/stops with per-type hooks, and exposes sysfs `format`, `events`, and `cpumask`. ACPI child devices determine actual PMU subtype and resources.
- Dependencies: ACPI namespace walking and resource parsing, perf core, cpuhotplug for choosing/migrating a node-local CPU, hrtimer for 32-bit polling.
- Risks/study notes: `tx2_uncore_event_update()` rollover logic for 32-bit counters uses `((1ULL << 32) - prev) + new` regardless of whether `new >= prev`, which overcounts normal forward progress unless counters are always reset near overflow boundaries; that deserves verification. The driver also assumes a single sampled channel/tile can be scaled linearly.
