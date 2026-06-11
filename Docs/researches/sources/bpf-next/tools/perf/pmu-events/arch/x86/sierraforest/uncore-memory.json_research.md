# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-memory.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-memory.json`
- Purpose: Sierra Forest integrated memory controller (`Unit: "IMC"`) event catalog covering DRAM command activity, queueing, throttling, self-refresh, and power-management observability.
- Important symbols/configuration: core families include activate/precharge counts (`UNC_M_ACT_COUNT.*`, `UNC_M_PRE_COUNT.*`), CAS counts split by subchannel (`SCH0`/`SCH1`) and access type, clocks (`UNC_M_CLOCKTICKS`, `UNC_M_HCLOCKTICKS`), RPQ/WPQ inserts and occupancies, read-buffer inserts/occupancies, powerdown/self-refresh, MR4 thermal signals, and throttle state counters. Most use `EventCode`+`UMask`; occupancies often omit `UMask`, implying fixed raw encodings.
- Dependencies: depends on perf understanding uncore IMC `PerPkg` events and the naming scheme for subchannels, pseudochannels, DIMMs, slots, and ranks.
- Integration role: provides the memory-controller side of perf’s uncore model, enabling bandwidth/latency/thermal studies and fine-grained queue pressure analysis at subchannel or pseudochannel scope.
- Risks: several descriptions are vague or placeholder-like (`PGT`, `UNC_M_POWER_THROTTLE_CYCLES.BW_SLOT*`), so semantic confidence depends on external hardware docs; many `Experimental` flags indicate possible instability; occupancy events without explicit `UMask` must stay aligned with parser expectations.
- Study notes: the file is structured around hierarchy names embedded in `EventName`: `SCHx`, `PCHx`, `DIMMx`, `RANKx`, `SLOTx`; RPQ/WPQ entries are a good signal for controller ingress pressure, while CAS/ACT/PRE combinations are the basis for page-hit/page-miss reasoning.
