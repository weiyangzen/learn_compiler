# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cxl.json

Source group: `group-004522-de64e0416831`
Grouped report: `Docs/researches/groups/group-004522-de64e0416831_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cxl.json`
Purpose: minimal raw event catalog for Sierra Forest CXL-related uncore units in this subset.

Important symbols/configuration:
- Defines only three events:
  - `UNC_B2CXL_CLOCKTICKS` on unit `B2CXL`
  - `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA` on unit `CXLCM`
  - `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA` on unit `CXLDP`
- Fields follow the same perf PMU-event schema as sibling files: `EventCode`, `EventName`, `Counter`, `PerPkg`, `Unit`, optional `UMask`.

Dependencies:
- No metric in the provided `srf-metrics.json` directly references these names.
- They still fit the same architecture-wide event namespace and can be composed into future derived metrics or direct perf event collection.

Integration role:
- Supplies the CXL-specific raw counters for link/domain clocking and data-path buffer/allocation activity, complementing the much richer CXL-related `CHA` TOR entries in `uncore-cache.json`.

Risks:
- Coverage is extremely narrow in this subset; anyone studying CXL behavior would need the rest of the Sierra Forest PMU catalog to avoid blind spots.
- Because the file is small, missing companion occupancy or bandwidth events are more noticeable than in the other catalogs.

Study notes:
- The units suggest three distinct CXL observation points: a bridge clock domain (`B2CXL`), a coherency/memory receive packing buffer (`CXLCM`), and a transmit-side data path (`CXLDP`).
- Treat this as enabling infrastructure rather than a full analysis surface by itself.
