# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-interconnect.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-interconnect.json`
- Purpose: Granite Rapids uncore interconnect PMU catalog spanning multiple units in one file: `B2CMI`, `B2HOT`, `B2UPI`, `IRP`, `MDF`, `UPI`, and `UBOX`.
- Important schema/symbols: each record uses `EventName`, `EventCode`, `Counter`, `Unit`, usually `PerPkg: "1"`, often `UMask`; some entries add `Experimental`, `PublicDescription`, or specialized aliases like `.EGRESS`, `.CLEAN`, `.DIRTY`, `.HIT_X2A`.
- Notable content groups: `B2CMI` dominates with directory hit/miss/update state transitions, IMC read/write traffic, tag hit/miss, tracker/prefetch CAM occupancy/insertions; `UPI` models Rx/Tx header matches, flits, power-state cycles, and Rx queue occupancy; `IRP` and `MDF` cover queue inserts/bypass/occupancy; `UBOX` covers received interrupt/message classes.
- Dependencies/integration role: this is data, not executable logic; it feeds perf’s x86 PMU-event database so users can resolve symbolic event names into raw encodings for Granite Rapids uncore interconnect blocks.
- Risks: many event families reuse the same `EventCode` with different `UMask` values; occupancy vs count semantics are mixed in one namespace; many entries are `Experimental`; some descriptions contain vendor typos/inconsistencies (`d2k`, `cisgress`, `B2HOT` clockticks wording), so interpretation should follow encoding fields first and prose second.
- Study notes: read by unit, not alphabetically; treat `Counter` restrictions and `PerPkg` as part of ABI; watch alias-like duplicates where names differ but encoding matches or nearly matches, especially around direct-to-core/UPI and UPI flit/header match events.
