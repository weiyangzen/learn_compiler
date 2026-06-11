# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/translation.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/translation.json`
- Purpose: minimal POWER10 supplemental catalog containing a few store/translation-adjacent raw events.
- Important symbols/config: `PM_ST_FWD`, `PM_ST_CMPL`, and `PM_ST_MISS_L1`.
- Dependencies: `PM_ST_MISS_L1` is consumed by derived miss-rate formulas; the others are useful standalone raw counters.
- Integration role: plugs small missing pieces into the POWER10 event namespace without duplicating the larger catalogs.
- Risks: the filename suggests translation-only scope, but two of the three visible events are generic store-path events; category naming is therefore loose.
- Study notes: this file is tiny, so it is best treated as an addendum to the main POWER10 catalogs rather than a self-contained subsystem.
