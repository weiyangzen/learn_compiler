# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-memory.json

Source group: `group-004473-4d642af773f7`
Grouped report: `Docs/researches/groups/group-004473-4d642af773f7_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-memory.json`
Purpose: Broadwell-X integrated memory controller (`iMC`) PMU event table. It covers DRAM command activity, major modes, queue pressure, power/throttle states, VMSE behavior, and fine-grained rank/bank/bank-group CAS access breakdowns.

Important symbols/configuration: common fields are `Unit: "iMC"`, `PerPkg: "1"`, `EventCode`, `UMask`, `Counter`, with some special fields:
`ScaleUnit: "64Bytes"` on `LLC_MISSES.MEM_READ/WRITE`, making them bandwidth-oriented aliases rather than literal LLC miss counts;
`Counter: "FIXED"` on `UNC_M_CLOCKTICKS`;
`Deprecated: "1"` on `UNC_M_DCLOCKTICKS`.
Major event families include:
`UNC_M_CAS_COUNT.*`, `UNC_M_ACT_COUNT.*`, `UNC_M_PRE_COUNT.*` for DRAM command flow;
`UNC_M_MAJOR_MODES.*`, `UNC_M_WMM_TO_RMM.*`, `UNC_M_WRONG_MM` for scheduler mode transitions;
`UNC_M_RPQ_*` and `UNC_M_WPQ_*` for read/write pending queues;
`UNC_M_POWER_*` for CKE, throttling, refresh, self-refresh, DLL-off, PPD;
large `UNC_M_RD_CAS_RANK*.*` / `UNC_M_WR_CAS_RANK*.*` matrices for per-rank/per-bank visibility.

Dependencies/integration role: this is a schema-backed perf event database for the memory-controller PMU. It integrates raw hardware encodings with perf-visible aliases and documentation, enabling higher-level memory bandwidth/latency/power analysis without embedding these encodings in code.

Risks: the file is very dense and repetition-heavy, so copy/paste drift is a real maintenance hazard. Visible rank coverage is asymmetric: ranks `0/1/4/5/6/7` have extensive bank listings, rank `2` is sparse in the visible text, and rank `3` is absent in the visible text; that may be intentional, but it is a completeness-review hotspot. The alias names `LLC_MISSES.MEM_READ/WRITE` are easy to misread as core PMU LLC events when they are actually derived iMC CAS counters scaled to 64-byte units.

Study notes: organize reading by use case. For bandwidth, start with `LLC_MISSES.MEM_READ/WRITE`, `UNC_M_CAS_COUNT.*`, and `UNC_M_CLOCKTICKS`. For latency/queueing, combine `RPQ/WPQ` inserts, not-empty cycles, and occupancy counters where available. For scheduler behavior, follow `READ/WRITE/ISOCH/PARTIAL` major modes and `WMM_TO_RMM` transitions. For locality/bank conflicts, use the rank/bank event matrices selectively; they are too large to treat as a flat list.
