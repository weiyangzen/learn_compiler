# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/other.json

Source group: `group-004495-fc96dd4e961f`
Grouped report: `Docs/researches/groups/group-004495-fc96dd4e961f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/other.json`
- Purpose: small supplemental event catalog for power-license state and a couple of offcore “any response” counters not placed in `memory.json`.
- Important symbols/configuration:
  - Power/turbo-license events: `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, `CORE_POWER.LVL2_TURBO_LICENSE`.
  - Offcore response events using filter MSRs: `OCR.OTHER.ANY_RESPONSE`, `OCR.STREAMING_WR.ANY_RESPONSE`.
  - Same schema style as other event files: `EventName`, `EventCode`, `UMask`, `Counter`, optional `MSRIndex`, `MSRValue`, `PublicDescription`, `SampleAfterValue`.
- Dependencies:
  - Power license events feed metrics like `tma_info_system_power_license{0,1,2}_utilization`.
  - `OCR.STREAMING_WR.ANY_RESPONSE` is referenced by `tma_streaming_stores`; `OCR.OTHER.ANY_RESPONSE` supports miscellaneous offcore accounting.
- Integration role: fills gaps in the raw event set needed by higher-level power and store-path metrics.
- Risks:
  - Turbo-license counters are usage indicators, not direct frequency measurements; they need correct interpretation alongside clock metrics.
  - `OCR.*` events again depend on exact offcore MSR filter programming.
  - Small file, but its symbols participate in derived formulas, so renames or filter mistakes would have outsized impact.
- Study notes:
  - Read this together with `icx-metrics.json` power and streaming-store metrics.
  - The `CORE_POWER.*` trio is effectively a coarse AVX/non-AVX execution-state classifier.
