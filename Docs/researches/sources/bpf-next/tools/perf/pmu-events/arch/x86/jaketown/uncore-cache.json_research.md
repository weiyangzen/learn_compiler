# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-cache.json

Source group: `group-004503-a6fbb08cbac4`
Grouped report: `Docs/researches/groups/group-004503-a6fbb08cbac4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-cache.json`
- Purpose: large catalog of Jaketown uncore PMU events for cache box (`CBOX`) and home agent (`HA`) monitoring, covering LLC lookups/victims, ring traffic, queue occupancy/retries, TOR activity, HA directory/bypass behavior, and HA-to-memory-controller flow control.
- Important symbols/configuration: every entry is parameterized by `Unit` (`CBOX` or `HA`) and usually `PerPkg: 1`, indicating package-scoped monitoring. Important families include `UNC_C_LLC_LOOKUP.*`, `UNC_C_LLC_VICTIMS.*`, `UNC_C_RING_*`, `UNC_C_RxR_*`, `UNC_C_TOR_*`, `UNC_H_DIRECTORY_*`, `UNC_H_REQUESTS.*`, `UNC_H_RING_*`, `UNC_H_TxR_*`, and HA credit starvation events such as `UNC_H_RPQ_CYCLES_NO_*` / `UNC_H_WPQ_CYCLES_NO_*`.
- Dependencies: depends on uncore PMU support in perf and on per-unit programming rules. Many public descriptions mention extra filter MSRs or box filters for opcode/NID/state matching, so these JSON entries are only part of the programming contract.
- Integration role: supplies the package-level cache/interconnect/memory-controller observability layer that complements core PMU events. This is the source material for studying LLC behavior, ring utilization, HA congestion, and memory-path backpressure.
- Risks: this file has the highest ABI/tooling sensitivity in the set. Unit-specific semantics matter, and several events require external filter configuration beyond `EventCode`/`UMask`. Counter availability differs by event, and occupancy/inserts/retries are easy to confuse. Descriptions explicitly warn that some subevent combinations are invalid and some lookup filters count nothing unless mandatory mask bits are set.
- Study notes: treat `CBOX` and `HA` as separate namespaces. For `CBOX`, focus on LLC lookup/victim/TOR/ring behavior; for `HA`, focus on request flow, directory actions, ring egress queues, and iMC credit starvation. The repeated occupancy/inserts/full/not-empty patterns suggest these events are intended to be combined into latency or congestion analyses rather than used in isolation.
