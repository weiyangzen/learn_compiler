# Research: sources/bpf-next/arch/powerpc/perf/power5+-pmu.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/power5+-pmu.c`
- Purpose: PMU backend for POWER5+ / POWER5++ processors.
- Important symbols/config: complex event-bus encoding macros, constraint generator `power5p_get_constraint()`, alternative selection including limited-PMC filtering, marked-instruction detection, and MMCR builder `power5p_compute_mmcr()`.
- Dependencies: integrates with `struct power_pmu`, POWER5-family MMCR layout, and generic perf event/cache abstractions.
- Integration role: handles this generation’s event-bus muxing, PMC assignment, marked-event MMCRA enablement, and generic/cache event alias exposure.
- Risks: event alternatives are policy-sensitive (`PPMU_ONLY_COUNT_RUN`, `PPMU_LIMITED_PMC_*` flags); bus-byte/unit mux logic is intricate and tightly coupled to hardware quirks.
- Study notes: compared with POWER5, this version adds richer alternative decoding and explicit handling for limited PMC5/6 events.
