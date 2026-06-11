# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-interconnect.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-interconnect.json`
- Purpose: uncore interconnect/arbiter event catalog for package-wide request tracking and occupancy.
- Important symbols/configuration: units are `ARB`, events focus on request counts and occupancy (`UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_REQ_TRK_*`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_DAT_OCCUPANCY.*`). `PerPkg: 1` marks package-scoped counting.
- Dependencies: these definitions rely on uncore PMU support rather than core PMU units. Some entries are flagged `Experimental`, and several are aliases or deprecations pointing to renamed forms.
- Integration role: this file is the interconnect-side complement to core offcore counters, exposing request traffic and in-flight occupancy in the arbiter/request tracker.
- Risks: aliasing is dense (`REQ_TRK_*` vs `TRK_*`), and deprecated names remain present. Occupancy events are per-cycle accumulators, while request events are transaction counts; mixing them without normalization will mislead latency estimates.
- Study notes: the file is small but conceptually important: it distinguishes “how many requests happened” from “how long requests remained resident.” `PerPkg` means aggregation scope differs from most core-unit files.
