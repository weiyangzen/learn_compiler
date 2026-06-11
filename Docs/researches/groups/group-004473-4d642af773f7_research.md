## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-io.json`
Purpose: declarative Broadwell-X uncore I/O PMU table for the `R2PCIe` unit. It maps perf event names to raw encodings for ring traffic, ingress/egress queues, IIO credits, SBo credits, stalls, and clockticks.

Important symbols/configuration: every record is schema-driven with `EventName`, `EventCode`, optional `UMask`, `Counter`, `Unit: "R2PCIe"`, and `PerPkg: "1"`. Repeated families show how the hardware is sliced:
`UNC_R2_RING_*_USED.*` for AD/AK/BL/IV rings and direction/polarity,
`UNC_R2_RxR_*` and `UNC_R2_TxR_*` for ingress/egress queue occupancy/full/not-empty,
`UNC_R2_IIO_CREDIT*` and `UNC_R2_IIO_CREDITS_*` for IIO credit state,
`UNC_R2_SBO0_*` and `UNC_R2_STALL_NO_SBO_CREDIT.*` for SBo credit pressure,
`UNC_R2_CLOCKTICKS` as a time base.

Dependencies/integration role: this file is data, not executable logic; it depends on perf’s pmu-events JSON schema and on the Broadwell-X uncore PMU naming/encoding conventions. `Counter` constraints are important operationally because some metrics are only valid on counters `0,1` or only `0`, which affects multiplexing and derived analyses.

Risks: there are visible naming/description inconsistencies in the `UNC_R2_TxR_NACK_CW.*` tail entries. Several `BriefDescription`/`PublicDescription` strings do not match the `EventName` suffixes (`UP_AD`, `UP_AK`, `UP_BL`), suggesting copy/paste drift. That is a documentation and usability risk even if encodings are correct. Queue metrics also mix occupancy-like and cycle-like semantics; misuse can lead to bad derived latency/occupancy calculations.

Study notes: treat this as a hardware event catalog, not a behavior spec. The most useful structure is by subsystem: ring utilization, queue depth/pressure, credit acquisition/use, and stalls. For performance analysis, pair occupancy accumulators with “cycles not empty/full” events, and use `CLOCKTICKS` as the normalization baseline.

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

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-power.json`
Purpose: Broadwell-X package control unit (`PCU`) PMU event table for package/core power-state residency, C-state transitions/demotions, thermal/power frequency limits, frequency transition time, and related power-management signals.

Important symbols/configuration: records use `Unit: "PCU"` and `PerPkg: "1"`. Key families are:
`UNC_P_CORE*_TRANSITION_CYCLES` and `UNC_P_DEMOTIONS_CORE*` for per-core C-state behavior,
`UNC_P_PKG_RESIDENCY_C*` for package residency,
`UNC_P_FREQ_MAX_*`, `UNC_P_FREQ_MIN_IO_P_CYCLES`, `UNC_P_FREQ_TRANS_CYCLES` for frequency control limits and transitions,
`UNC_P_POWER_STATE_OCCUPANCY.*` with explicit `Filter: "occ_sel=..."` for occupancy-style core-state counting,
`UNC_P_PROCHOT_*`, `UNC_P_VR_HOT_CYCLES`, `UNC_P_MEMORY_PHASE_SHEDDING_CYCLES` for throttling/thermal signals,
`UNC_P_CLOCKTICKS` as the fixed-rate wall-time-like baseline.

Dependencies/integration role: this JSON supplies perf with raw PCU event definitions and required filter strings. It bridges package-level firmware/power-management state into the perf event namespace, complementing core PMU and uncore functional units like memory or I/O.

Risks: occupancy events are filter-sensitive; `EventCode 0x80` is reused with different `occ_sel` values, so losing the `Filter` changes semantics completely. Per-core event expansion is repetitive and prone to transcription errors. These metrics are also easy to misinterpret as direct performance counters when many are policy/state indicators rather than workload counters.

Study notes: use `UNC_P_CLOCKTICKS` to normalize residency and throttle durations. Separate three layers mentally: residency (`PKG_RESIDENCY_*`), transition overhead (`*_TRANSITION_CYCLES`), and limiting factors (`FREQ_MAX_*`, `PROCHOT`, `VR_HOT`). The occupancy events are especially useful because they summarize “how many cores were in a state” rather than just “whether the package was in a state.”

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/virtual-memory.json`
Purpose: core PMU event table for TLB and page-walk behavior on Broadwell-X. It covers DTLB/ITLB load and store miss paths, STLB hits, completed walks by page size, page-walk duration, EPT walk cycles, page-walker cache locality, and TLB flushes.

Important symbols/configuration: unlike the uncore files, these entries are core PMU-style and omit a `Unit` field. Common schema fields are `EventCode`, `UMask`, `Counter`, with notable additions:
`Errata` on many walk-related events (`BDM69`, sometimes `BDM98`),
`SampleAfterValue` hints for sampling defaults.
Major families:
`DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*` for misses, STLB hits, completed walks, and walk duration;
`EPT.WALK_CYCLES` for virtualization-related extended page table walks;
`PAGE_WALKER_LOADS.*` for where walker loads hit (`L1`, `L2`, `L3`, `MEMORY`);
`ITLB.ITLB_FLUSH` and `TLB_FLUSH.*` for flush activity.

Dependencies/integration role: this file feeds perf’s architectural event database for virtual-memory diagnostics. It integrates page-translation costs into perf’s event naming layer so users can profile address-translation pressure alongside cache and pipeline metrics.

Risks: the errata tags matter; many of the most interesting walk metrics are explicitly affected by documented hardware issues, so they should be treated cautiously in precise analysis. Several `PublicDescription` strings appear copy-adapted across load/store/ITLB variants, which can blur distinctions if consumed blindly. `SampleAfterValue` is guidance, not meaning; it should not be confused with event semantics.

Study notes: separate translation outcomes from translation cost. Use `*_MISS_CAUSES_A_WALK` and `STLB_HIT*` to understand miss resolution paths; use `*_WALK_COMPLETED*`, `*_WALK_DURATION`, and `PAGE_WALKER_LOADS.*` to study walk latency and cache residency. `EPT.WALK_CYCLES` is the virtualization-specific branch and should be analyzed independently from ordinary DTLB/ITLB misses.
