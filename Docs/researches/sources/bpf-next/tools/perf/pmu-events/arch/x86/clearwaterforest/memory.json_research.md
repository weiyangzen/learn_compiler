# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/memory.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/memory.json`
- Purpose: Clearwater Forest offcore memory request events specifically for demand data reads and RFOs that miss the L3.
- Important symbols/config: both entries use `EventCode: 0xB7`, `UMask: 0x1`, and offcore-response MSR programming via `MSRIndex: 0x1a6,0x1a7`, with long `MSRValue` filters distinguishing demand-data-read vs RFO miss classes.
- Dependencies/integration: relies on offcore-response MSR filtering support, same mechanism as `OCR.*` entries in `cache.json`.
- Integration role: narrower specialization of offcore events for L3-miss memory traffic, likely used for memory-bandwidth and miss-source studies.
- Risks: the semantics are almost entirely encoded in opaque MSR filter values, so maintenance requires matching those values to hardware documentation. PDIST availability is again narrower than the displayed counter range suggests.
- Study notes: this is effectively an offcore-response extension file; compare its `MSRValue` filters with the more general `OCR.*.ANY_RESPONSE` events in `cache.json`.
