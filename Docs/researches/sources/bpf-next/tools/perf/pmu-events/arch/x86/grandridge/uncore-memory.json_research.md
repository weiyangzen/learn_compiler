# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-memory.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-memory.json`
- Purpose: Grand Ridge integrated memory controller (`IMC`) event definitions for DRAM activates/precharges/CAS, queue inserts/occupancy, throttling, power-down, MR4 refresh/temperature behavior, and subchannel/pseudochannel activity.
- Important symbols/config: `Unit: "IMC"` throughout; many events are split by `SCH0/SCH1`, `PCH0/PCH1`, rank, or DIMM slot. `UNC_M_CAS_COUNT_*`, `UNC_M_RPQ_*`, and `UNC_M_WPQ_*` are the main bandwidth/queue families; `UNC_M_CLOCKTICKS` and `UNC_M_HCLOCKTICKS` provide timing baselines.
- Dependencies/integration: Works with perf’s uncore-memory PMU support and the broader Grand Ridge PMU catalog. The file encodes the controller topology directly in names rather than in external schema.
- Risks/study notes: Many events are labeled `Experimental`; several descriptions are vague or placeholder-like, especially thermal/throttle entries. Because topology is embedded in names and masks, validation should focus on whether subchannel/pseudochannel masks are internally consistent and whether sampling users understand these are per-package IMC views, not per-core metrics.
