# Research: sources/bpf-next/arch/powerpc/perf/mpc7450-pmu.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/mpc7450-pmu.c`
- Purpose: PMU backend for MPC7450-family processors.
- Important symbols/config: event classification (`mpc7450_classify_event()`), threshold handling (`mpc7450_threshold_use()`), constraint tables (`pmcbits`, `classbits`), alternative event table, and `struct power_pmu mpc7450_pmu`.
- Dependencies: plugs into the generic PowerPC `power_pmu` framework and MMCR register model.
- Integration role: validates raw event encodings, allocates PMCs under family-specific constraints, computes MMCR0/1/2 values, and supplies generic/cache event mappings for perf’s generic APIs.
- Risks: small but architecture-specific constraint solver; threshold bits share MMCR state, so incompatible grouped events can be invalid even if individual events are valid.
- Study notes: classification into “any PMC / restricted sets / fixed PMC” drives most of the scheduling logic.
