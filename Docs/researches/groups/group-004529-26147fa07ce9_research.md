## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-memory.json`
This JSON is the Skylake-X `iMC` uncore PMU event catalog for memory-controller traffic, power state, queueing, and DRAM topology visibility. It is declarative input for `perf` event discovery rather than executable logic.

Important symbols/configuration:
- Common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit: "iMC"`, and `PerPkg: "1"`.
- User-facing aliases `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` are derived from `UNC_M_CAS_COUNT.*` and add `ScaleUnit: "64Bytes"` for bandwidth-style interpretation.
- Fixed/reference events include `UNC_M_CLOCKTICKS` and fixed-counter `UNC_M_CLOCKTICKS_F`.
- A few entries define derived metrics inline via `MetricExpr`/`MetricName`, notably `power_channel_ppd` and `power_self_refresh`.
- Large event families cover DRAM activates/precharges/CAS counts, major modes (`READ`/`WRITE`/`PARTIAL`/`ISOCH`), RPQ/WPQ occupancy and inserts, power throttling, and exhaustive rank/bank/bank-group scoped `RD_CAS`/`WR_CAS` matrices.

Dependencies/integration role:
- Depends on the perf PMU-events JSON loader understanding Intel uncore event fields and exposing them for Skylake-X `iMC` devices.
- Integrates as the source of event names, descriptions, scaling, and formulas for `perf list/stat/record` on memory-controller PMUs.

Risks:
- Many events are flagged `Experimental`, so ABI/user-visible names may be less stable or less validated.
- The file is huge and repetitive; rank/bank matrices are easy to corrupt or desynchronize when editing.
- Interpretation risk is high: some events count cycles, some commands, some occupancy accumulations, and some are per-channel but marked `PerPkg`.
- Several closely related names differ only by mode/filter (`RD`, `RD_REG`, `RD_UNDERFILL`, `RD_RMM`, `RD_WMM`), so misuse can produce misleading analysis.

Study notes:
- Read this as a schema inventory grouped by subsystem: bandwidth (`CAS_COUNT`), page behavior (`ACT`/`PRE`), scheduler state (`MAJOR_MODES`, `PREEMPTION`), queue pressure (`RPQ`/`WPQ`), power/throttle, then topology-specific bank/rank probes.
- The `LLC_MISSES.*` aliases are notable because they convert low-level CAS commands into more approachable bandwidth counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-power.json`
This file defines Skylake-X `PCU` uncore power-management events. Its purpose is to expose package power/frequency limiting, package C-state residency, phase shedding, and thermal throttling through `perf`.

Important symbols/configuration:
- Every entry uses `Unit: "PCU"` and mostly `Counter: "0,1,2,3"` with `PerPkg: "1"`.
- Core timing anchor is `UNC_P_CLOCKTICKS`, described as fixed 1 GHz `pclk` wall-time style measurement.
- Frequency-control visibility includes `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_FREQ_MIN_IO_P_CYCLES`, and `UNC_P_FREQ_TRANS_CYCLES`.
- Package residency events are explicit: `UNC_P_PKG_RESIDENCY_C0_CYCLES`, `C2E`, `C3`, `C6`.
- Occupancy event `UNC_P_POWER_STATE_OCCUPANCY.*` reuses `EventCode: 0x80` with different `UMask` values for core C-state population.

Dependencies/integration role:
- Consumed by the perf PMU event loader for the Skylake-X `PCU` PMU.
- Supplies package-level power/thermal observability complementary to `iMC` memory-power events.

Risks:
- Almost all events are marked `Experimental`, so semantics may be less battle-tested.
- Residency and transition events are easy to misread together: descriptions explicitly say residency excludes transition time.
- The occupancy events represent counts of cores in a state, not simple boolean residency.

Study notes:
- `UNC_P_CLOCKTICKS` is the normalization baseline for most cycle-based package power analysis.
- This file is narrower than `uncore-memory.json`: mostly control-loop and residency instrumentation, not traffic accounting.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/virtual-memory.json`
This is the Skylake-X core PMU event catalog for TLB misses, page walks, EPT walks, and TLB flushes. It describes virtual-memory translation costs visible to `perf`.

Important symbols/configuration:
- Event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_PENDING`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`.
- Several events share the same `EventCode` and distinguish meaning through `UMask`; e.g. load-page-walk events use `EventCode: 0x08`.
- `CounterMask: "1"` on `*.WALK_ACTIVE` marks a cycle-level “at least one PMH busy” condition, while `*.WALK_PENDING` counts per busy PMH per cycle.
- `SampleAfterValue` is present throughout, indicating recommended sampling thresholds for perf tooling.
- Page-size specificity is encoded in event names like `WALK_COMPLETED_4K`, `2M_4M`, `1G`.

Dependencies/integration role:
- Depends on perf’s generic core PMU event parser rather than uncore units.
- Provides the event metadata used when profiling translation overhead, TLB reach, and virtualization-related EPT activity.

Risks:
- `WALK_ACTIVE` vs `WALK_PENDING` are semantically close but materially different; confusing them breaks latency/parallelism interpretation.
- Descriptions note that EPT page-walk duration is excluded from some Skylake events, so virtualization analysis must not assume symmetry with native walks.
- The file exposes only events, not the formulas needed to derive miss cost; users must normalize externally.

Study notes:
- The clean separation of load/store/instruction TLB paths is useful for pinpointing whether translation pressure is data-side or frontend-side.
- `STLB_HIT` events are the key “not a full walk” counters and are worth pairing with `MISS_CAUSES_A_WALK`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/cache.json`
This is a large Snow Ridge core-cache PMU catalog covering L1/L2/LLC behavior, memory-bound stalls, retired memory uops, and a substantial set of `OCR.*` offcore-response events. It is the most ABI/tooling-sensitive file in this subset because many events require auxiliary MSR programming.

Important symbols/configuration:
- Standard cache events include `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, `DL1.DIRTY_EVICTION`, `CORE_REJECT_L2Q.ANY`, `L2_REJECT_XQ.ANY`, and `MEM_BOUND_STALLS.*`.
- PEBS-capable retired-memory events carry `PEBS: "1"` and often `Data_LA: "1"`, e.g. `MEM_LOAD_UOPS_RETIRED.*` and `MEM_UOPS_RETIRED.*`.
- `OCR.*` events use `EventCode: 0xB7` plus `MSRIndex`/`MSRValue` selectors; these are effectively parameterized offcore-response encodings.
- Some `OCR.*` entries are deprecated aliases kept for compatibility, redirecting to `OCR.DEMAND_DATA_AND_L1PF_RD.*`.
- `SampleAfterValue` is pervasive and seems tuned differently for ordinary counters vs offcore-response events.

Dependencies/integration role:
- Consumed by perf’s core PMU event loader, with special handling for offcore-response events that must program the listed MSRs.
- Integrates core cache, frontend memory stall, and PEBS-visible retired-load taxonomies into one user-facing event namespace.

Risks:
- Offcore-response entries are fragile: `MSRIndex`/`MSRValue` must stay exact or the event silently measures the wrong traffic class.
- Deprecated aliases create name surface area that tooling or users may still depend on.
- Similar `OCR` names differ only in request type or snoop outcome; manual edits are error-prone.
- Mixing structural events (`L2_REQUEST.MISS`) with retired events (`MEM_LOAD_UOPS_RETIRED.*`) can lead to invalid comparisons if users ignore pipeline stage differences.

Study notes:
- Conceptually split this file into four blocks: core cache access/reject counters, memory-stall counters, PEBS retired-memory counters, and offcore-response `OCR.*`.
- The `OCR.*.OUTSTANDING` variants are latency-style accumulators, not simple request counts.
- `TOPDOWN_FE_BOUND.ICACHE` is the bridge from cache events into top-down analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/counter.json`
This file is a compact hardware-topology descriptor for Snow Ridge PMU counter availability by unit. It does not define events; it defines how many fixed and generic counters each PMU block exposes.

Important symbols/configuration:
- Units listed: `core`, `CHA`, `IIO`, `IRP`, `iMC`, `M2M`, `M2PCIe`, `PCU`, `UBOX`.
- `core` exposes `3` fixed and `4` generic counters.
- `iMC` exposes `1` fixed and `4` generic counters.
- Most uncore blocks expose `4` generic counters; `IRP` and `UBOX` are smaller.

Dependencies/integration role:
- Serves as capability metadata for perf PMU event scheduling/validation on Snow Ridge.
- Complements per-event JSON files by telling tooling how many concurrent counters each unit can actually host.

Risks:
- There is a typing inconsistency: `UBOX` uses numeric `CountersNumFixed: 1` while most other values are strings. A tolerant parser is likely assumed.
- If this file drifts from real hardware or driver exposure, perf may oversubscribe or unnecessarily reject event groupings.

Study notes:
- This file is the quick reference for “can these events be grouped?” questions.
- The presence of separate entries for many uncore units shows the event files should be read alongside PMU namespace/unit selection, not as globally interchangeable counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/floating-point.json`
This file defines a small Snow Ridge floating-point PMU subset focused on divide activity and FP assists. It is a narrow, execution-side catalog rather than a broad FP taxonomy.

Important symbols/configuration:
- `CYCLES_DIV_BUSY.FPDIV` counts divider busy cycles via `EventCode: 0xcd`, `UMask: 0x2`.
- `MACHINE_CLEARS.FP_ASSIST` counts retired FP operations requiring microcode assist via `EventCode: 0xc3`, `UMask: 0x4`.
- `UOPS_RETIRED.FPDIV` is PEBS-capable (`PEBS: "1"`) and counts retired FP divide uops using `EventCode: 0xc2`, `UMask: 0x8`.

Dependencies/integration role:
- Loaded by perf as part of Snow Ridge core PMU event definitions.
- Complements general execution analysis by distinguishing divider utilization from actual retired divide throughput and from costly FP assists.

Risks:
- `CYCLES_DIV_BUSY.FPDIV` does not imply stalls; treating it as stall time would overstate impact.
- `MACHINE_CLEARS.FP_ASSIST` is not a count of FP instructions or uops, only microcode-assist incidents.
- The file is minimal, so users may overgeneralize from these few counters.

Study notes:
- The useful pairing is divider occupancy (`CYCLES_DIV_BUSY`) against retired divides (`UOPS_RETIRED.FPDIV`) to infer throughput pressure.
- `FP_ASSIST` is the anomaly/debug counter in this set.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/frontend.json`
This JSON defines a small Snow Ridge frontend event set for branch-address clears, decode restriction, and instruction-cache access quality. It targets fetch/decode inefficiency rather than execution or memory retirement.

Important symbols/configuration:
- `BACLEARS.*` uses one `EventCode: 0xe6` with `UMask` variants for `ANY`, `COND`, `INDIRECT`, `RETURN`, and `UNCOND`.
- `DECODE_RESTRICTION.PREDECODE_WRONG` tracks decode throttling caused by wrong instruction-length prediction.
- `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` share `EventCode: 0x80` and distinguish behavior with `UMask`.

Dependencies/integration role:
- Consumed by perf’s Snow Ridge core PMU definitions and often paired with cache/topdown events from other JSON files.
- Supplies low-level frontend counters that help explain fetch-path inefficiency before execution begins.

Risks:
- `BACLEARS` measure corrected frontend predictions, not all branch mispredictions; users can mis-map them to generic branch accuracy.
- `ICACHE.*` descriptions explicitly count new line/byte-chunk accesses, so they are not raw fetch-cycle counters.
- The small scope means missing companion events from other files may be necessary to form a full frontend diagnosis.

Study notes:
- This file is best read together with Snow Ridge cache events such as `TOPDOWN_FE_BOUND.ICACHE`.
- `BACLEARS` family gives useful branch-type partitioning without introducing a large event surface.
