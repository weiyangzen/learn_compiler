# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/cache.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/cache.json`
- Purpose: core-cache PMU event catalog for Elkhart Lake, covering L1/L2/LLC activity, memory-bound stalls, retired memory uops, and a large offcore-response (`OCR.*`) matrix.
- Important symbols/configuration: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; some events add `PEBS`, `Data_LA`, `MSRIndex`, and `MSRValue` for precise sampling and offcore filter programming. `counter` availability is consistently `0,1,2,3`.
- Notable families: `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, `MEM_BOUND_STALLS.*`, `MEM_LOAD_UOPS_RETIRED.*`, `MEM_UOPS_RETIRED.*`, and many `OCR.*` variants that split by request type and snoop outcome. Several `OCR.DEMAND_DATA_RD.*` names are explicitly marked `Deprecated` in favor of `OCR.DEMAND_DATA_AND_L1PF_RD.*`.
- Dependencies/integration: this file depends on the perf PMU-events JSON schema and on model-specific offcore-response programming via `MSRIndex`/`MSRValue`. It also integrates with metrics in `ehl-metrics.json` through shared event names like `LONGEST_LAT_CACHE.MISS`.
- Risks: the file is dense and alias-heavy, so consumers must preserve exact names and deprecation handling. Offcore events are easy to mis-handle because they require extra MSR programming, and the schema mixes plain events with latency-style “OUTSTANDING” counters.
- Study notes: Elkhart Lake cache analysis here is split between direct cache events and offcore response filters. The deprecated/new-name pairs show a naming migration from demand-only views to combined demand-plus-prefetch views.
