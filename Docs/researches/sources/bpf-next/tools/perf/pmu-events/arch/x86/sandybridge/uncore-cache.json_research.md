# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/uncore-cache.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/uncore-cache.json`
- Purpose: Sandy Bridge uncore CBox/L3 cache event catalog for lookup state classification and cross-snoop responses.
- Important symbols/config: all entries declare `Unit: "CBOX"` and `PerPkg: "1"`; `UNC_CBO_CACHE_LOOKUP.*` partitions requests by request type and MESI result, while `UNC_CBO_XSNP_RESPONSE.*` partitions snoop outcomes by source (`XCORE`, `EXTERNAL`, `EVICTION`) and hit type.
- Dependencies/integration: depends on `counter.json` capacity for `CBOX`; complements core-side LLC/offcore events with package-scoped uncore visibility.
- Risks/study notes: uncore events have different scope and scheduling rules from core PMU events, so mixing them in analysis requires care. The `UMask` encodings are dense bitfields; read naming first, encoding second.
