# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cache.json

Source group: `group-004522-de64e0416831`
Grouped report: `Docs/researches/groups/group-004522-de64e0416831_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cache.json`
Purpose: raw event definition catalog for Sierra Forest cache/home-agent uncore PMUs, primarily `CHA` and `CHACMS`, with exhaustive filters for LLC lookups, TOR activity, snoop/filter state, directory behavior, and IO/CXL traffic.

Important symbols/configuration:
- Core fields are `EventName`, `EventCode`, `Counter`, `Unit`, with optional `UMask`, `PortMask`, `PublicDescription`, `PerPkg`, and `Experimental`.
- `PerPkg: "1"` is universal here, indicating package-scoped accounting.
- `Unit` distinguishes programming domains: mostly `CHA`, with a few `CHACMS`.
- A major structural pattern is mirrored `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*` families, using parallel filter encodings but different event codes (`0x35` vs `0x36`).
- The catalog is heavily taxonomy-driven: `IA` vs `IO`, `HIT` vs `MISS`, `LOCAL` vs `REMOTE`, DDR/PMM/CXL targets, and opcode classes (`DRD`, `RFO`, `ITOM`, `WCIL`, `PCIRDCUR`, etc.).

Dependencies:
- `srf-metrics.json` directly consumes several events from here, including `UNC_CHA_TOR_INSERTS.IO_*`, `UNC_CHA_TOR_INSERTS.IA_MISS_*`, `UNC_CHA_REQUESTS.READS_*`, `UNC_CHA_REQUESTS.WRITES_*`, and `UNC_CHA_CLOCKTICKS`.
- Occupancy-style latency metrics depend on pairing `TOR_OCCUPANCY` counters with corresponding `TOR_INSERTS` counters and time bases like `UNC_CHA_CLOCKTICKS`.

Integration role:
- This file is the raw programmable substrate for Sierra Forest uncore cache analysis in perf. Metrics and ad hoc perf commands can target these names to study LLC access patterns, IO coherence traffic, snoop-filter pressure, and local/remote memory routing.

Risks:
- The giant hex `UMask` values encode complex filter combinations; they are hard to audit and easy to mistype.
- Many entries are marked `Experimental`, so downstream consumers should expect instability or reduced documentation confidence.
- Some events have constrained counters (`Counter: "0"` for many occupancy events), which matters for multiplexing and simultaneous collection.
- The catalog is large and repetitive; name collisions or copy/paste filter mistakes would be difficult to spot by inspection.

Study notes:
- The clearest way to navigate is by family: `LLC_LOOKUP`, `REQUESTS`, `TOR_INSERTS`, `TOR_OCCUPANCY`, `LLC_VICTIMS`, `REMOTE_SF`, `SF_EVICTION`, `OSB`.
- The `TOR_INSERTS`/`TOR_OCCUPANCY` mirroring is especially important: it enables both throughput and average-latency style derived metrics.
- This file also exposes Sierra Forest’s broader memory fabric concerns: not just CPU cache traffic, but IO coherence and CXL-targeted transactions.
