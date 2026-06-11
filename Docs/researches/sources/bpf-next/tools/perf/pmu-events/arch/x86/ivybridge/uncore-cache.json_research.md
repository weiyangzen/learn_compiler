# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/uncore-cache.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/uncore-cache.json`
- Purpose: uncore LLC/CBox event table for Ivy Bridge, focused on cache lookup state breakdowns and cross-snoop responses.
- Important symbols/configuration: all events are `PerPkg: 1`, `Unit: "CBOX"`, use only counters `0,1`, and classify LLC accesses by requester/type plus MESI result through `UNC_CBO_CACHE_LOOKUP.*` and `UNC_CBO_XSNP_RESPONSE.*`.
- Dependencies: higher-level cache-coherency or socket-level diagnostics can build on these names, but the formulas are not in this prompt.
- Integration role: provides package-wide uncore observability that complements core-side `MEM_LOAD_*` events; it can explain whether LLC hits/misses or snoop traffic came from reads, writes, external snoops, or eviction paths.
- Risks: the same `EventCode` with dense `UMask` encodings makes copy/paste mistakes easy; interpreting `MISS/HIT/HITM` also requires knowing whether the origin was xcore, external, or eviction traffic.
- Study notes: read these as coherence-state counters, not generic cache-hit counters; the `Unit` and `PerPkg` fields are essential because these are socket resources, not per-thread PMUs.
