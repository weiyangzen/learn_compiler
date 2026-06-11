# Research: sources/binutils-gdb/gprofng/src/hwc_intel_icelake.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

## `sources/binutils-gdb/gprofng/src/hwc_intel_icelake.h`

Purpose: declares `intelIcelakeList[]`, a large Intel Ice Lake event table encoding raw perf events, extra config registers, PEBS/front-end modifiers, and default sample periods.

Important symbols/configuration:
- `SH(val, n)` is a generic bit-shift helper for composing perf config fields.
- `I(...)` expands directly into designated `Hwcentry` fields rather than calling `INIT_HWC`.
- Fields encoded:
  - `.config`: event, umask, edge, cmask, inv
  - `.config1`: multiplexed use for `offcore_rsp`, `ldlat`, or `frontend`
  - `.val`: default sampling period
  - `.use_perf_event_type = 1`, `.type = PERF_TYPE_RAW`, `.reg_num = REGNO_ANY`
- Includes fixed/general-counter aliases (`inst_retired.any`, `topdown.slots`, `cpu_clk_unhalted.*`) and many offcore-response (`ocr.*`) selectors.

Dependencies/integration:
- Depends on `Hwcentry` layout exposing config/config1/val fields and perf-specific metadata.
- Unlike the AMD/ARM tables, this header fully models Intel multi-register events and precise-load latency qualifiers.
- Integrates with Linux perf raw event interfaces, especially PEBS, offcore response filtering, and Topdown/TMA metrics.

Risks:
- Highest maintenance risk in the prompt: event correctness depends on many bitfields and overloaded `.config1` usage.
- Alias density is high (`decode.lcp`/`ild_stall.lcp`, `icache_data.stalls`/`icache_16b.ifdata_stall`, fixed vs general counter variants), so higher layers must deduplicate semantics.
- Many entries are precise or require special conditions (`Supports address when precise`, `Must be precise`); misuse could silently degrade accuracy.
- Some events encode SNC, PMM, Optane, and remote/local topology assumptions; portability across Ice Lake deployments depends on platform memory configuration.

Study notes:
- This header is effectively a PMU ABI description for Ice Lake, not just a name list.
- Default periods vary widely per event, implying curated sampling behavior rather than a uniform threshold.
- Offcore-response events are the key complexity: event `0xb7` is reused with distinct `config1` filters to express source/topology semantics.
