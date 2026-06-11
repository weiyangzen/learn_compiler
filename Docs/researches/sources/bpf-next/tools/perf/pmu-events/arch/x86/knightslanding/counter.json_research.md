# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/counter.json

Source group: `group-004505-2bf54da23371`
Grouped report: `Docs/researches/groups/group-004505-2bf54da23371_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/counter.json`
- Purpose: declares per-unit counter inventory for Knights Landing PMUs.
- Important symbols/configuration: units listed are `core`, `CHA`, `EDC_ECLK`, `EDC_UCLK`, `iMC_DCLK`, `iMC_UCLK`, and `M2PCIe`. `core` has `3` fixed and `2` generic counters; all other listed units expose `4` generic and `0` fixed counters.
- Dependencies: consumed by tooling that needs PMU capacity metadata to validate event placement or present hardware capabilities.
- Integration role: this file is the sizing companion to the event JSON files; it tells the event consumer how many programmable/fixed slots exist per PMU block.
- Risks: field typing is inconsistent. Most counts are strings, but `iMC_UCLK.CountersNumGeneric` is a bare number `4`, which can break strict schema consumers.
- Study notes: only the `core` unit advertises fixed counters here, matching the fixed-counter references seen in `pipeline.json`.
