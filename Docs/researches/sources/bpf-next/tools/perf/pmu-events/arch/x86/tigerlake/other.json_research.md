# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/other.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/other.json`
- Purpose: Small Tiger Lake miscellaneous table for AVX license-level power state tracking and one offcore-response streaming-store event.
- Important symbols/config: `CORE_POWER.LVL{0,1,2}_TURBO_LICENSE` partitions runtime by AVX/non-AVX turbo-license level using event `0x28` with different `UMask`s; `OCR.STREAMING_WR.ANY_RESPONSE` is an MSR-filtered offcore-response event with paired `EventCode` and `MSRIndex`.
- Dependencies/integration: Depends on the same offcore-response MSR programming model used in `cache.json`; power-license counters complement `floating-point.json` because vector width/intensity can explain shifts between license levels.
- Risks/study notes: The file is sparse but semantically dense; license-level events are easy to misuse as direct instruction counters when they are actually cycle residency measures.
