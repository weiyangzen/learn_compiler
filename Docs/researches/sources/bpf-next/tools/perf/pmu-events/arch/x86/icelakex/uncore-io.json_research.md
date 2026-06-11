# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json/chunk-e3e3519ae782-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json/chunk-e3e3519ae782-00002-of-00003_research.md` |
| 3 | 524288-547294 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json/chunk-e3e3519ae782-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e3e3519ae782-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`

This chunk is a large declarative event table for `perf` uncore PMU support on `x86/icelakex`, specifically I/O-related units. It maps human-readable `EventName` strings to raw selector fields (`EventCode`, `UMask`, `Counter`, optional `PortMask`/`FCMask`) plus descriptions. The visible portion covers mostly `IIO`, `iio_free_running`, and later `M2PCIe` units, so the file is effectively ABI-like metadata for naming and programming hardware counters rather than executable logic.

Important schema fields visible here are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `PublicDescription`, and optional `Experimental`, `PortMask`, `FCMask`. `Counter` constrains which hardware counters can host the event (`0,1,2,3`, `2,3`, single counters for freerun parts). `PerPkg: "1"` marks package-scoped events. `PortMask` is heavily used to split one base event across `PART0`..`PART7` and `IOMMU0`/`IOMMU1` (`0x100`, `0x200`), while `FCMask` appears to further classify traffic classes. The file follows repeated families: `UNC_IIO_BANDWIDTH_IN.*_FREERUN` and `UNC_IIO_CLOCKTICKS*`; completion buffer inserts/occupancy (`UNC_IIO_COMP_BUF_*`); outbound/inbound data and transaction request families mirrored between bytes/DWs (`UNC_IIO_DATA_REQ_*`) and transactions (`UNC_IIO_TXN_REQ_*`); arbitration/request lifecycle events (`INBOUND_ARB_REQ`, `INBOUND_ARB_WON`, `REQ_FROM_PCIE_PASS_CMPL`, `CL_CMPL`, `CMPL`); IOMMU/IOTLB/page-walk/cache invalidation events (`UNC_IIO_IOMMU0/1/3.*`, `UNC_IIO_PWT_OCCUPANCY`); and `M2PCIe` credit accounting events such as `UNC_M2P_AG0_AD_CRD_ACQUIRED*` and `...OCCUPANCY*`.

Dependencies and integration are entirely data-driven in the visible chunk: consumers must understand this JSON schema and the hardware encoding conventions behind `EventCode` plus masks. Integration role is to let perf expose stable symbolic event names for Ice Lake uncore I/O PMUs without hardcoding the full event catalog in C. The biggest risks are metadata correctness and maintainability rather than control-flow bugs: this table is repetitive, so copy/paste drift is plausible; there are already suspicious description mismatches in visible entries (for example some `PART3`/`PART4`/`PART5`/`PART6`/`PART7` `PublicDescription` texts repeat the wrong part number, and `UNC_IIO_TXN_REQ_BY_CPU.PEER_WRITE.IOMMU0` is not visible while `...IOMMU1` is). Mixed hex casing (`0xC1` vs `0xc1`) is probably harmless for a tolerant parser but is another sign of manual generation or editing. Study notes: read this as grouped templates around a small set of base event codes (`0xC0`, `0xC1`, `0x83`, `0x84`, `0x86`-`0x92`, `0x40`-`0x43`, `0x80`-`0x82`), where `UMask` selects operation type and `PortMask` selects lane/port/IOMMU target. This is only a partial chunk; the file is truncated mid-`UNC_M2P_AG0_AD_CRD_OCCUPANCY*`, so any full-file conclusions should be deferred.

### Chunk 2: `chunk-e3e3519ae782-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`

This chunk is a data-only PMU event catalog for Ice Lake Xeon uncore I/O, focused on `M2PCIe` events. Each visible entry maps a symbolic perf event name to hardware selector fields such as `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and descriptive text. Most events are marked `"Experimental": "1"` and `"PerPkg": "1"`.

Important visible event families include CMS agent credit acquisition/occupancy (`UNC_M2P_AG*_AD/BL_CRD_*`), M2PCIe/IIO credit use/acquire/reject (`UNC_M2P_IIO_CREDITS_*`), local/remote P2P credit taken/returned/wait events, horizontal/vertical ring utilization and starvation, ingress/egress queue occupancy/inserts/full/not-empty events, transgress buffer starvation/bypass/allocation/occupancy, and CMS vertical/horizontal egress metrics. `EventCode` plus `UMask` is the effective hardware encoding; `Counter` constrains usable counters, often `0,1,2,3`, with some occupancy-style events limited to `0,1`.

The integration role is to feed perf’s PMU event generation/lookup pipeline so users can refer to names like `UNC_M2P_RxR_OCCUPANCY.AD_ALL` instead of raw event codes. `Unit: "M2PCIe"` ties these events to the uncore M2PCIe PMU unit, while `PerPkg` indicates package-scoped counting.

Risks visible in this chunk are mostly metadata correctness issues. The chunk starts and ends mid-JSON, so this fragment alone is not parseable. Some descriptions appear mismatched: `UNC_M2P_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` have brief/public descriptions saying Transgress 4/5. `UNC_M2P_LOCAL_P2P_DED_RETURNED_0.MS2IOSF3_*` repeats `UMask` values already used by `MS2IOSF2_*`, which could alias distinct event names if present in the full file unchanged. Several `_1` IIO credit descriptions mention CMS Port 0 despite event names implying port 1. Hex casing is inconsistent (`0xaf` vs `0xAF`, `0x2D` vs `0x2d`), likely harmless if parsers normalize but worth checking. Some descriptions say “Not Full” for `CYCLES_FULL`, suggesting copy/paste drift.

Study notes: treat this as ABI-like data, not executable logic. Small naming, mask, or description errors can affect `perf list` discoverability, user interpretation, or raw event programming. When editing, validate JSON syntax on the full file, preserve event-name compatibility, and compare suspicious `EventCode`/`UMask` mappings against the vendor event source rather than normalizing mechanically.

### Chunk 3: `chunk-e3e3519ae782-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`

This chunk is the tail of a JSON PMU event table for Ice Lake Xeon uncore I/O events, specifically `M2PCIe` vertical ring utilization counters. It defines perf event metadata consumed by perf’s PMU event machinery rather than executable logic.

Important event families visible here:

- `UNC_M2P_VERT_RING_AD_IN_USE.*`
  - `EventCode`: `0xb0`
  - Variants: `DN_EVEN`, `DN_ODD`, `UP_EVEN`, `UP_ODD`
- `UNC_M2P_VERT_RING_AK_IN_USE.*`
  - `EventCode`: `0xb1`
- `UNC_M2P_VERT_RING_BL_IN_USE.*`
  - `EventCode`: `0xb2`
- `UNC_M2P_VERT_RING_IV_IN_USE.*`
  - `EventCode`: `0xb3`
  - Variants shown: `DN`, `UP`
- `UNC_M2P_VERT_RING_AKC_IN_USE.*`
  - `EventCode`: `0xb4`
- `UNC_M2P_VERT_RING_TGC_IN_USE.*`
  - `EventCode`: `0xb5`

Common configuration fields:

- `Counter`: `"0,1,2,3"` allows these events on counters 0 through 3.
- `Experimental`: `"1"` marks all visible events as experimental.
- `PerPkg`: `"1"` scopes the events per package.
- `Unit`: `"M2PCIe"` ties the events to the M2PCIe uncore PMU unit.
- `UMask` encodes directional/sub-ring selection:
  - `0x1`: `UP_EVEN` or `UP`
  - `0x2`: `UP_ODD`
  - `0x4`: `DN_EVEN` or `DN`
  - `0x8`: `DN_ODD`

The descriptions define ring-use cycle counters: they count cycles where a vertical ring is in use at a ring stop, including packets passing by or being sunk, but excluding packets sent from the ring stop. Most families model two directional rings split by up/down and even/odd routing. The `IV` family is different in this chunk: descriptions say there is only one IV ring and suggest combining up/down selections when monitoring even or odd behavior, though only `UP` and `DN` entries are visible here.

Dependencies are schema-level: consumers must understand perf PMU event JSON fields such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, and description fields. There are no code imports or runtime dependencies in the chunk itself.

Integration role: this data lets `perf list` and related perf tooling expose named Ice Lake Xeon uncore M2PCIe ring events and translate user-facing event names into event code plus umask encodings.

Risks and gotchas:

- Several `PublicDescription` strings appear copy-derived and contain wording artifacts, e.g. missing spaces after periods and references like “JKT” or “in --”, which may confuse users but likely do not affect parsing.
- The repeated descriptions are long and highly similar, increasing maintenance risk if one event family has different semantics.
- Because all visible events are marked experimental, users should treat measurements as potentially less stable or less validated.
- The chunk starts mid-object context and ends the JSON array, so validity of the full file cannot be established from this partial view alone.

Study notes: understand the naming convention as `UNC_M2P_VERT_RING_<ring>_IN_USE.<direction_variant>`, then map each ring family to its `EventCode` and each variant to its `UMask`. The main semantic distinction is which vertical ring protocol is being measured: `AD`, `AK`, `BL`, `IV`, `AKC`, or `TGC`.
