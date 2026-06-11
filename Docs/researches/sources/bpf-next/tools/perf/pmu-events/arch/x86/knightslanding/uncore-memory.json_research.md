# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/uncore-memory.json

Source group: `group-004506-79f88b557c56`
Grouped report: `Docs/researches/groups/group-004506-79f88b557c56_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/uncore-memory.json`
- Purpose: PMU event table for Knights Landing memory controllers, covering MCDRAM/EDC and DDR/iMC activity across multiple clock domains.
- Important symbols/config: `UNC_E_EDC_ACCESS.*` distinguishes MCDRAM cache hit/miss and clean/dirty/invalid outcomes on `EDC_UCLK`; `UNC_E_RPQ_INSERTS` and `UNC_E_WPQ_INSERTS` count MCDRAM read/write queue inserts on `EDC_ECLK`; `UNC_M_CAS_COUNT.{RD,WR,ALL}` exposes DDR CAS traffic on `iMC_DCLK`. Clock-only anchors are `UNC_E_E_CLOCKTICKS`, `UNC_E_U_CLOCKTICKS`, `UNC_M_D_CLOCKTICKS`, and `UNC_M_U_CLOCKTICKS`.
- Dependencies: consumers must treat `Unit` as semantically important because identical field shapes represent different hardware clock domains (`EDC_ECLK`, `EDC_UCLK`, `iMC_DCLK`, `iMC_UCLK`). Some descriptions explicitly constrain validity to cache/hybrid modes.
- Integration role: this is the package-memory counterpart to the CHA and M2PCIe files. It provides the raw ingredients for bandwidth, hit/miss, and mode-aware MCDRAM-vs-DDR analysis.
- Risks: mode dependence matters: several `UNC_E_EDC_ACCESS.*` events are explicitly invalid outside cache/hybrid modes, but that constraint is only in prose. Tooling cannot infer memory-mode legality from structured fields. Clock tick events also lack `EventCode`, so parsers must support non-raw aliases.
- Study notes: the file is intentionally compact. The key conceptual split is MCDRAM cache-controller behavior versus DDR command traffic; combining `RPQ/WPQ` inserts with `CAS_COUNT` and clock ticks should be enough to derive high-level utilization metrics.
