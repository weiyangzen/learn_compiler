# Research: sources/bpf-next/drivers/perf/marvell_cn10k_tad_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/marvell_cn10k_tad_pmu.c`
- Purpose: Marvell CN10K LLC-TAD PMU driver that aggregates counts from multiple distributed TAD regions into one logical perf PMU.
- Important symbols: `struct tad_region`, `struct tad_pmu`, `TAD_PFC()`/`TAD_PRF()` register macros, and the v1/v2 event tables.
- Hardware model: each perf event uses one counter index across every mapped region; reads sum all regional `PFC` values, and start/stop writes `PRF[CNTSEL]` across all regions.
- Configuration surface: `events/` list differs for base vs Odyssey-like v2 hardware; `format/` is just `config:0-7`; `cpumask` reports the current owner CPU.
- Dependencies: platform properties `marvell,tad-page-size`, `marvell,tad-pmu-page-size`, and `marvell,tad-cnt`; perf core; hotplug migration only on CPU offline.
- Integration role: probe maps one MMIO window per TAD slice by stepping through a single resource, registers a dynamic hotplug state, and publishes a PMU named `tad`.
- Risk: `event_init` does not validate raw event values beyond PMU type and disabled/off state; arbitrary `config` values can be written straight into `PRF[CNTSEL]`.
- Risk: probe sets `region_cnt = tad_cnt` even if the `for` loop exits early because the resource range is exhausted, which would leave later read/write loops using uninitialized region bases.
- Risk: PMU name is a fixed literal `"tad"`; multiple instances would collide at perf registration time.
- Study notes: unlike the other Marvell PMUs here, this one has no overflow IRQ and no special per-event sysfs metadata beyond the static event catalog.
