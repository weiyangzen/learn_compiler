# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-memory.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-memory.json`
- Purpose: large iMC/uncore memory-controller event table for Cascade Lake X, exposing DRAM traffic, queueing, power-state, Optane PMM, scoreboard, and per-rank/per-bank observability to `perf`.
- Important symbols/config: nearly every record is `Unit: "iMC"` and `PerPkg: "1"`, with `Counter: "0,1,2,3"` except special cases like `FIXED`. Key fields are `EventName`, `EventCode`, `UMask`, optional `MetricExpr`/`MetricName`, `ScaleUnit`, and `Experimental`.
- Dependencies/integration: this data depends on the x86 uncore PMU event parser and iMC register programming model; derived metrics explicitly reference sibling events in the same table, e.g. `UNC_M_PMM_BANDWIDTH.TOTAL`, `UNC_M_PMM_READ_LATENCY`, `power_channel_ppd`, `power_self_refresh`.
- Integration role: it is the architecture-specific catalog behind human-readable uncore event aliases such as `LLC_MISSES.MEM_READ`, queue occupancy counters, PMM bandwidth/latency metrics, and fine-grained bank/rank access selectors.
- Risks: very dense table with many `Experimental` entries and repeated templates, so bad copy/paste is a real maintenance risk. Visible inconsistencies include descriptions that do not match names in a few places, e.g. `UNC_M_PMM_RPQ_INSERTS` has a write-queue brief description, and some `WMM_TO_RMM` descriptions look swapped/repeated. Metric correctness also depends on consumers honoring `ScaleUnit`, fixed-counter handling, and cross-event references.
- Study notes: the file is organized in families:
  - DRAM CAS/ACT/PRE and major-mode behavior (`UNC_M_CAS_COUNT.*`, `UNC_M_ACT_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_MAJOR_MODES.*`).
  - Queue/latency behavior (`UNC_M_RPQ_*`, `UNC_M_WPQ_*`).
  - PMM/Optane command, queue, and bandwidth/latency metrics (`UNC_M_PMM_*`).
  - Power/throttle/self-refresh (`UNC_M_POWER_*`).
  - Near-memory/tag/scoreboard/far-memory mode diagnostics (`UNC_M_SB_*`, `UNC_M_TAGCHK.*`).
  - Extensive per-rank/per-bank read/write CAS event grids (`UNC_M_RD_CAS_RANK*.*`, `UNC_M_WR_CAS_RANK*.*`), which are mechanically generated and likely easiest to audit by pattern rather than individually.
