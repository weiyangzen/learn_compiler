# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/uncore-cache.json

Source group: `group-004506-79f88b557c56`
Grouped report: `Docs/researches/groups/group-004506-79f88b557c56_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/uncore-cache.json`
- Purpose: declarative PMU event table for Knights Landing uncore cache/home-agent fabric, mostly `CHA` unit events. It maps perf-visible names to raw encodings via `EventCode`, `UMask`, `Counter`, `PerPkg`, and `Unit`.
- Important symbols/config: major families are `UNC_C_TOR_INSERTS.*` and `UNC_H_TOR_{INSERTS,OCCUPANCY}.*` for TOR activity, `UNC_H_SF_LOOKUP.*` and `UNC_H_CACHE_LINES_VICTIMIZED.*` for LLC/SF lookup and victim behavior, `UNC_H_INGRESS_*` and `UNC_H_TG_INGRESS_*` for queueing/retry pressure, `UNC_H_EGRESS_{HORZ,VERT}_*` plus `UNC_H_{HORZ,VERT}_RING_*` for mesh/ring utilization, and `UNC_H_AG{0,1}_*` credit/stall events for the two CMS agents. `Counter: "0"` on occupancy-style events signals narrower counter availability than throughput events.
- Dependencies: schema is plain JSON records with stable field names; consumers must understand optional fields like missing `UMask` on clock events (`UNC_H_CLOCK`, `UNC_H_U_CLOCKTICKS`) and treat event names as canonical identifiers.
- Integration role: this file is effectively ABI-like data for perf’s raw-event encoder on KNL. The repeated naming conventions encode topology dimensions in the event name itself: agent (`AG0/AG1`), direction (`HORZ/VERT`, `UP/DN`, `LEFT/RIGHT`), ring class (`AD/AK/BL/IV`), and queue/source (`IPQ/IRQ/PRQ/ISMQ`).
- Risks: there is heavy duplication and bit-pattern regularity, so copy/paste drift is the main maintenance hazard. Mixed “count” vs “occupancy per cycle” semantics share similar names, and some descriptions are broad or repetitive, so tooling must rely on raw fields rather than prose. Events with the same `EventCode` but different semantic groups depend entirely on correct `UMask`.
- Study notes: read this as clustered sub-encodings, not as independent one-offs. The file exposes KNL’s mesh/cache pipeline structure directly: ingress queues feed TOR/SF lookups, then CMS transgress/egress/ring transport, with separate backpressure observability via credits, full/not-empty, starvation, bypass, bounce, and stall counters.
