# Research: sources/bpf-next/arch/powerpc/perf/power6-pmu.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power6-pmu.c`
Purpose: POWER6 PMU backend for perf; validates raw event encodings, derives MMCR0/MMCR1/MMCRA programming, exposes generic/cache event mappings, and registers the PMU only on `PVR_POWER6`.
Key symbols/config: POWER6 raw-event bitfield macros (`PM_PMC_SH`, `PM_UNIT_SH`, `PM_LLA`, `PM_BUSEVENT_MSK`), marked-instruction lookup tables, `p6_compute_mmcr()`, `p6_get_constraint()`, `p6_get_alternatives()`, `power6_pmu`.
Dependencies/integration: relies on `internal.h` PMU framework (`struct power_pmu`, `register_power_pmu`, MMCR/MMCRA flags), perf core enums, and SPR/PVR helpers from PowerPC asm headers.
Risks/study notes: much of correctness is table-driven and architecture-specific; conflicts are rejected via resource/byte-lane checks, limited PMC5/6 events are special-cased, and marked-instruction detection depends on subtle direct/bus-event decoding.
