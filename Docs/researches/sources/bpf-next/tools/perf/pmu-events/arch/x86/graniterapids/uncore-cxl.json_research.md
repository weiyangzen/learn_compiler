# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cxl.json

Source group: `group-004487-a2c77989399a`
Grouped report: `Docs/researches/groups/group-004487-a2c77989399a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cxl.json`

Purpose: minimal uncore CXL PMU table for Granite Rapids, covering one clock event and two buffer/allocation events across distinct CXL-related units.

Important symbols/configuration:
- Units are `B2CXL`, `CXLCM`, and `CXLDP`, each with one event in this subset.
- `UNC_B2CXL_CLOCKTICKS` is a per-package clock/tick baseline event with `PortMask`.
- `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA` counts allocations into a memory-data packing buffer and is limited to counters `4-7`.
- `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA` counts allocations into an M2S data AGF and is limited to counters `0-3`.

Dependencies:
- Depends on perf uncore unit selection and per-package aggregation.
- Counter ranges are unit/event specific, so scheduling logic must respect asymmetric availability.

Integration role:
- Complements the much larger CHA/CXL coverage in `uncore-cache.json` with standalone CXL fabric datapath/control-unit counters.
- Provides coarse observability into CXL transport-side buffering rather than cache/home-agent transaction classes.

Risks:
- Very sparse coverage in this file means consumers may assume broader CXL visibility than is actually defined here.
- Non-overlapping counter sets (`0-3` vs `4-7`) matter if a session tries to combine both events on the same PMU block.

Study notes:
- This subset looks intentionally foundational: one timing event plus one receive-buffer and one transmit-buffer allocation event.
- Use it as a unit map for where dedicated CXL PMU support exists outside the CHA-centric uncore tables.
