# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json/chunk-7a3167c7b044-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json/chunk-7a3167c7b044-00002-of-00003_research.md` |
| 3 | 524288-532172 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json/chunk-7a3167c7b044-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7a3167c7b044-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`

This chunk is a large JSON array of Intel Snow Ridge X uncore I/O PMU event definitions consumed by Linux `perf`’s PMU events tooling. It describes IIO, IIO free-running, and M2PCIe events for PCIe, IOMMU, inbound/outbound request tracking, completion-buffer behavior, and bandwidth-derived metrics.

Important schema fields visible here include `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, `PublicDescription`, `PortMask`, `FCMask`, `Filter`, `MetricExpr`, `MetricName`, `ScaleUnit`, and `Experimental`. These are declarative event metadata rather than executable code. `EventName` values follow hierarchical naming such as `UNC_IIO_DATA_REQ_OF_CPU.MEM_READ.PART0`, where suffixes distinguish request type, direction, target, and lane/port partition. `Counter` constrains usable hardware counters, while `EventCode`, `UMask`, `PortMask`, and `FCMask` encode PMU selector/filter bits.

The file defines several event families. `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE` are higher-level metrics with `MetricExpr` aggregating `UNC_IIO_DATA_REQ_OF_CPU.MEM_*` parts and `ScaleUnit` of `4Bytes`. `UNC_IIO_BANDWIDTH_IN.PART*_FREERUN` and `UNC_IIO_CLOCKTICKS_FREERUN` use `Unit: iio_free_running` and event code `0xff`. Most ordinary programmable IIO events use `Unit: IIO`; later entries introduce `Unit: M2PCIe` for CMS agent credit events.

Dependencies are implicit: correctness depends on `perf`’s JSON event parser understanding these field names and on the Snow Ridge X PMU driver exposing matching units such as `IIO`, `iio_free_running`, and `M2PCIe`. Metric expressions depend on referenced event names existing in this or adjacent chunks of the same file. The event data also depends on Intel PMU semantics for `EventCode`, `UMask`, masks, counter availability, and per-package counting.

Integration role: this file maps human-readable `perf stat -e` event names and metric names to low-level uncore PMU encodings for the Snow Ridge X architecture. It enables users and tools to measure PCIe bandwidth, IOMMU cache behavior, request arbitration, request completion, outbound/inbound transactions, peer-to-peer traffic, and low-level debug-bus/mask-match activity without manually programming raw event selectors.

Risks and quirks visible in this chunk include many `Experimental: "1"` events, so consumers should treat their semantics as less stable. There are repeated event patterns where small copy/paste mistakes can matter; visible examples include descriptions for some completion-buffer `PART3`/`PART4`/`PART5`/`PART6`/`PART7` entries referring to the wrong “Part” in `PublicDescription`. There is also an apparent asymmetry in `UNC_IIO_TXN_REQ_BY_CPU.PEER_WRITE.IOMMU0`, whose `PortMask` and description say Type 1 / `0x200`, unlike other `IOMMU0` entries that use Type 0 / `0x100`. Mixed hex casing is present but likely harmless if parsed numerically.

Study notes: read these entries as a hardware event catalog. The key dimensions are direction (`REQ_BY_CPU` outbound vs `REQ_OF_CPU` inbound), quantity (`DATA` in 4-byte DWs vs `TXN` in requests/cache-line transactions), target/type (`MEM`, `CFG`, `IO`, `PEER`, `MSG`, `ATOMIC`, `CMPD`), and topology selector (`PART0`-`PART7`, `IOMMU0`, `IOMMU1`). `PortMask` selects lane/slot/IOMMU target, `UMask` selects sub-event meaning, and `Counter` restricts schedulability. Since this is chunk 1 of 3, references and trailing M2PCIe definitions may continue outside the provided view.

### Chunk 2: `chunk-7a3167c7b044-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`

This chunk is a partial JSON PMU event table for Snow Ridge x86 uncore I/O, specifically many `UNC_M2P_*` events on the `M2PCIe` unit. It is data consumed by perf’s PMU event tooling, not executable code: each object maps a human event name to hardware encoding fields such as `EventCode`, `UMask`, valid `Counter`s, `Unit`, package scope, and descriptions.

Important configuration fields are consistent across the visible entries: `Unit: "M2PCIe"`, usually `PerPkg: "1"`, often `Experimental: "1"`, and counters commonly `0,1,2,3`, with some occupancy/not-empty events limited to `0,1`. Event families cover CMS agent AD/BL credit acquired/occupancy by transgress, M2P/IIO credit usage and rejection for `DRS`, `NCB`, `NCS`, local/remote P2P shared and dedicated credit flow, ring bounce/starvation/use counters, ingress/egress queue occupancy/inserts/full/not-empty counters, horizontal/vertical transgress buffer behavior, anti-deadlock slot use, bypass, NACK, and injection starvation.

The visible naming scheme is the main integration contract. `EventName` values such as `UNC_M2P_RxR_INSERTS.AD_ALL`, `UNC_M2P_TxR_HORZ_OCCUPANCY.BL_CRD`, or `UNC_M2P_VERT_RING_AD_IN_USE.UP_EVEN` are what users and generated perf tables depend on. `EventCode` plus `UMask` forms the hardware selector; suffixes distinguish ring type, direction, credit class, CMS agent, port, or transgress index.

Dependencies are implicit: this file depends on perf’s pmu-events JSON schema and generator accepting these fields, and on the kernel/perf uncore PMU exposing an `M2PCIe` unit for Snow Ridge. There are no source-level imports in the chunk.

Risks visible in this chunk are mostly data quality risks. The chunk begins and ends mid-JSON, so full-file validity cannot be confirmed from this view. Several entries appear copy-pasted or inconsistent: `UNC_M2P_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` describe “Transgress 4/5”; `UNC_M2P_LOCAL_P2P_DED_RETURNED_0.MS2IOSF3_*` reuse `UMask` values already used for `MS2IOSF2_*`; some “Cycles ... Full” public descriptions say “Not Full”; some `_1` IIO credit descriptions still mention CMS Port 0; and vertical bypass events retain “CMS Vertical ADS Used” wording. These may affect documentation clarity or, for duplicated/mismatched masks, measurement correctness.

Study notes: treat this file as ABI-like metadata for perf users. Small textual errors can mislead `perf list`, while `EventName`, `EventCode`, `UMask`, `Counter`, and `Unit` changes can alter actual event programming. The repeated `ALL == Credited + Uncredited` patterns encode combined masks, so verify combined `UMask` values against the component masks when auditing.

### Chunk 3: `chunk-7a3167c7b044-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`

Partial JSON view from a `perf` PMU event table for Snow Ridge X uncore I/O events. The visible entries describe M2PCIe uncore ring-utilization events, intended to be consumed by Linux `perf` PMU event tooling and converted into named events users can select.

Important visible event symbols are:

- `UNC_M2P_VERT_RING_BL_IN_USE.UP_ODD`
- `UNC_M2P_VERT_RING_IV_IN_USE.DN`
- `UNC_M2P_VERT_RING_IV_IN_USE.UP`
- `UNC_M2P_VERT_RING_TGC_IN_USE.DN_EVEN`
- `UNC_M2P_VERT_RING_TGC_IN_USE.DN_ODD`
- `UNC_M2P_VERT_RING_TGC_IN_USE.UP_EVEN`
- `UNC_M2P_VERT_RING_TGC_IN_USE.UP_ODD`

Each event object defines `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, and package/experimental metadata. The visible unit is consistently `M2PCIe`; counters are `0,1,2,3`; `PerPkg` is enabled; and all visible events are marked `Experimental`.

The `EventCode` values group related ring metrics: `0xb2` for vertical BL ring, `0xb3` for vertical IV ring, and `0xb5` for vertical TGC ring. `UMask` distinguishes direction and ring half/selection: visible examples include `0x1`, `0x2`, `0x4`, and `0x8`.

Integration role: this file is data consumed by perf’s PMU event generation path, not executable code. Correct field spelling and JSON validity matter because downstream tooling maps `EventName` plus `EventCode`/`UMask` into usable perf aliases for the Snow Ridge X uncore PMU.

Risks and caveats:

- This is only the final chunk of the file; the opening JSON structure and earlier event objects are not visible.
- The chunk starts mid-object or mid-string context, so validity of the full JSON cannot be verified from this excerpt alone.
- Descriptions contain dense topology assumptions about clockwise/counter-clockwise rings, left/right ring sides, and CBo placement. Misinterpreting `UP`, `DN`, `EVEN`, and `ODD` can lead to incorrect aggregation.
- The IV ring description says there is only one IV ring and advises selecting both `UP_EVEN`/`DN_EVEN` or `UP_ODD`/`DN_ODD`, but the visible IV entries are only `.DN` and `.UP`; related variants may be in unavailable chunks.

Study notes: treat these entries as architecture-specific PMU aliases. The key learning target is how `EventCode` identifies the hardware event class while `UMask` selects a subcondition such as direction or even/odd ring. The descriptions are important operational documentation, especially because ring direction semantics change depending on which side of the topology the CBo/ring stop is on.
