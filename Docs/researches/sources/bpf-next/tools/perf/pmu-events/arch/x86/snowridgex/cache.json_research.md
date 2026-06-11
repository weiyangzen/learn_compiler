# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/cache.json

Source group: `group-004529-26147fa07ce9`
Grouped report: `Docs/researches/groups/group-004529-26147fa07ce9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/cache.json`
This is a large Snow Ridge core-cache PMU catalog covering L1/L2/LLC behavior, memory-bound stalls, retired memory uops, and a substantial set of `OCR.*` offcore-response events. It is the most ABI/tooling-sensitive file in this subset because many events require auxiliary MSR programming.

Important symbols/configuration:
- Standard cache events include `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, `DL1.DIRTY_EVICTION`, `CORE_REJECT_L2Q.ANY`, `L2_REJECT_XQ.ANY`, and `MEM_BOUND_STALLS.*`.
- PEBS-capable retired-memory events carry `PEBS: "1"` and often `Data_LA: "1"`, e.g. `MEM_LOAD_UOPS_RETIRED.*` and `MEM_UOPS_RETIRED.*`.
- `OCR.*` events use `EventCode: 0xB7` plus `MSRIndex`/`MSRValue` selectors; these are effectively parameterized offcore-response encodings.
- Some `OCR.*` entries are deprecated aliases kept for compatibility, redirecting to `OCR.DEMAND_DATA_AND_L1PF_RD.*`.
- `SampleAfterValue` is pervasive and seems tuned differently for ordinary counters vs offcore-response events.

Dependencies/integration role:
- Consumed by perf’s core PMU event loader, with special handling for offcore-response events that must program the listed MSRs.
- Integrates core cache, frontend memory stall, and PEBS-visible retired-load taxonomies into one user-facing event namespace.

Risks:
- Offcore-response entries are fragile: `MSRIndex`/`MSRValue` must stay exact or the event silently measures the wrong traffic class.
- Deprecated aliases create name surface area that tooling or users may still depend on.
- Similar `OCR` names differ only in request type or snoop outcome; manual edits are error-prone.
- Mixing structural events (`L2_REQUEST.MISS`) with retired events (`MEM_LOAD_UOPS_RETIRED.*`) can lead to invalid comparisons if users ignore pipeline stage differences.

Study notes:
- Conceptually split this file into four blocks: core cache access/reject counters, memory-stall counters, PEBS retired-memory counters, and offcore-response `OCR.*`.
- The `OCR.*.OUTSTANDING` variants are latency-style accumulators, not simple request counts.
- `TOPDOWN_FE_BOUND.ICACHE` is the bridge from cache events into top-down analysis.
