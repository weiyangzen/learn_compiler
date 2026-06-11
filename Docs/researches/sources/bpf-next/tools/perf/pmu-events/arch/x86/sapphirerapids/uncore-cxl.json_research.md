# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cxl.json

Source group: `group-004519-227c9200a449`
Grouped report: `Docs/researches/groups/group-004519-227c9200a449_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cxl.json`

Purpose: declarative PMU event table for Sapphire Rapids uncore CXL blocks, consumed by `perf` PMU-events infrastructure rather than executable code. It defines named events, descriptions, counter masks, event select codes, unit masks, PMU unit names, and package scope for two uncore units: `CXLCM` and `CXLDP`.

Important symbols/configuration:
- Core schema fields visible here are `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and optional `Experimental`.
- `Unit: "CXLCM"` entries cover receive/tx controller activity such as `*_FLITS.*`, `*_PACK_BUF_INSERTS.*`, `*_PACK_BUF_NE.*`, `*_PACK_BUF_FULL.*`, `*_AGF_INSERTS.*`, and misc error/control events like `UNC_CXLCM_RxC_MISC.CRC_ERRORS`.
- `Unit: "CXLDP"` entries define a smaller set centered on datapath clock ticks and `TxC_AGF_INSERTS.*` traffic classes.
- Counter availability is encoded explicitly and differs by block/direction: many `CXLCM` receive-path events use counters `4,5,6,7`, transmit-path events use `0,1,2,3`, and clocktick events span all counters for that unit.
- `PerPkg: "1"` indicates package-scoped aggregation. `Experimental: "1"` flags many events as not fully stabilized.

Dependencies and integration role:
- This file depends on the perf JSON event schema conventions and on kernel/user-space PMU alias generation for x86 uncore events.
- `EventCode` + `UMask` pairs are the ABI-relevant hardware encoding; `EventName` is the user-facing symbolic alias exposed through perf tooling.
- The file acts as architecture/model-specific metadata for Sapphire Rapids, letting perf map human-readable CXL event names onto raw uncore PMU programming.

Risks:
- Several descriptions appear inconsistent with event names, suggesting copy/paste hazards. Examples visible here include `CACHE_REQ1` described as cache response allocation, and some `CACHE_RSP*` / `CACHE_REQ*` descriptions not matching the suffix.
- Typos such as `Mem Rxx` and repeated generic text reduce confidence in semantic accuracy even if encodings are correct.
- Because many events are marked experimental, downstream consumers should expect naming or interpretation churn.
- Counter restrictions are critical: scheduling failures or multiplexing surprises can occur if tooling assumes all counters are equivalent.

Study notes:
- Treat this file as hardware event metadata, not logic; the main things to verify are encoding uniqueness, naming consistency, and counter/unit scoping.
- Groupings are best understood by prefix:
  - `RxC` vs `TxC` for receive/transmit controller paths.
  - `FLITS`, `AGF_INSERTS`, `PACK_BUF_*`, `MISC`, `CLOCKTICKS` for traffic, queueing, and timing categories.
- When reviewing or extending similar files, compare `EventName` suffixes against `UMask` patterns and descriptions carefully; semantic mismatches here would silently produce misleading perf reports.
