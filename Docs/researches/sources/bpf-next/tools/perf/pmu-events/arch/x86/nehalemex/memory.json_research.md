# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/memory.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/memory.json`
Defines Nehalem EX DRAM- and LLC-miss-oriented offcore memory events. It is effectively a condensed specialization of the larger `OFFCORE_RESPONSE.*` space, focusing on `ANY_DRAM`, `LOCAL_DRAM`, `REMOTE_DRAM`, and `ANY_LLC_MISS` variants across request classes such as `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `DEMAND_*`, `PF_*`, and `COREWB`.

Important configuration is dominated by `EventCode: 0xB7`, `Counter: "2"`, `MSRIndex: "0x1A6"`, and distinct `MSRValue` filters. The event families encode request type in the low bits and response class in the high bits, which is visible from the repeated hex patterns.

Integration role: a memory-latency/topology subset for Nehalem EX, likely intended to make DRAM/local-vs-remote analysis easier than scanning the much larger cache file. Dependencies are the same offcore-response schema conventions seen elsewhere.

Risks: because almost every entry differs only by `EventName` and `MSRValue`, a single wrong hex constant would produce a plausible but incorrect event. Study note: the main learning pattern is the taxonomy of request classes (`DEMAND`, `PF`, `RFO`, `IFETCH`, `COREWB`) crossed with response locality (`LOCAL_DRAM`, `REMOTE_DRAM`, `ANY_LLC_MISS`).
