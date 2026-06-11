# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/other.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/other.json`
- Purpose: miscellaneous Alder Lake PMU definitions that do not fit cache/frontend/pipeline buckets, including assists, power-license signals, streaming-store OCR filters, and uncore queue saturation.
- Important symbols/configuration: `ASSISTS.HARDWARE` and `ASSISTS.PAGE_FAULT` extend assist coverage beyond FP; `CORE_POWER.LICENSE_*` expose power-license states; `OCR.*STREAMING_WR*` define response-qualified streaming-store filters via MSR payloads; `XQ.FULL_CYCLES` tracks request queue backpressure.
- Dependencies: OCR entries again depend on offcore response filter MSRs. `LBR_INSERTS.ANY` is marked deprecated in favor of `MISC_RETIRED.LBR_INSERTS`, so LBR accounting also depends on branch-recording enablement described in related descriptions elsewhere.
- Integration role: this file fills gaps needed for specialized studies such as assist-heavy workloads, streaming stores, or queue pressure that are not captured by the main thematic files.
- Risks: small file, but semantics are heterogeneous; grouping these events together can hide that some are core execution signals while others are offcore/OCR filters. Deprecated LBR aliasing can cause duplicate exposure.
- Study notes: the practical clusters are assists, branch-record/LBR bookkeeping, streaming-store OCR filters, and queue saturation. `CORE_POWER.LICENSE_*` stands out as opaque without external architectural documentation.
