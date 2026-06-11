# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/counter.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/counter.json`
- Purpose: declares PMU counter inventory per unit on Sapphire Rapids.
- Important symbols/config: each object has `Unit`, `CountersNumFixed`, `CountersNumGeneric`; `core` exposes `4` fixed and `8` generic counters, while uncore units such as `PCU`, `IIO`, `CHA`, `UPI`, `CXLCM`, `UBOX`, `MDF` expose only generic counters with varying widths.
- Dependencies/integration: this is capacity metadata for event scheduling; other event JSON files depend on these limits when `perf` decides whether a set of events is simultaneously programmable.
- Risks: unit names are hardware-domain specific and heterogeneous; misreading core vs uncore capacities will lead to invalid multiplexing assumptions, especially with `CXLCM` having `8` generic counters while many others have `4` or fewer.
- Study notes: treat this as the resource map for the directory; it explains why many event files restrict `Counter` sets and why fixed-counter architectural events are special.
