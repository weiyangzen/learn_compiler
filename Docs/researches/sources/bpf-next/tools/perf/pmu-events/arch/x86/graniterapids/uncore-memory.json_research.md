# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-memory.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-memory.json`
- Purpose: Granite Rapids integrated memory controller (`IMC`) PMU catalog covering DRAM command traffic, subchannel CAS activity, read/write queue behavior, refresh/power/throttle states, and DIMM/rank-specific residency counters.
- Important schema/symbols: units are uniformly `IMC`; common fields are `EventCode`, `UMask`, `Counter`, `PerPkg`; naming encodes topology such as `SCH0/SCH1`, `PCH0/PCH1`, `DIMM0/1`, and `RANK0..3`.
- Notable content groups: activate/precharge/CAS events, `RDB` and `RPQ/WPQ` insert/occupancy events, refresh-rate and MR4 thermal-refresh controls, powerdown/self-refresh cycles, and DIMM throttle-state counters.
- Dependencies/integration role: this JSON supplies perf’s raw IMC event definitions for Granite Rapids, letting memory-traffic tools use stable symbolic names for channel/subchannel instrumentation.
- Risks: some descriptions are ambiguous or weak (`Precharge due to (?)`); many entries are `Experimental`; occupancy events often omit `UMask` and are distinguished mainly by `EventCode`; subchannel/pseudochannel naming can be confused if `SCH*` and `PCH*` are not tracked carefully.
- Study notes: separate command counters from queue occupancy counters; `RD_UNDERFILL` and related variants deserve special attention because they split demand-like traffic further than the broad `RD`/`WR` groups; `PCH0/PCH1` aggregates are not interchangeable with `SCHx_PCHy` leaf events.
