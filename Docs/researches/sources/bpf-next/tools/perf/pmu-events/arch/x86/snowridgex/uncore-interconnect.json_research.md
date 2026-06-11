# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json/chunk-344bceb89480-00001-of-00002_research.md` |
| 2 | 262144-321228 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json/chunk-344bceb89480-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-344bceb89480-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`

Partial JSON event table for Linux `perf` PMU aliases on Snow Ridge X uncore interconnect hardware. The visible entries describe package-level (`"PerPkg": "1"`) uncore events for `IRP` and `M2M` units, mapping human-readable `EventName` aliases to hardware selector fields such as `EventCode`, `UMask`, and allowed `Counter` sets.

Important schema fields are consistent with perf PMU event JSON: `EventName`, `BriefDescription`, optional `PublicDescription`, `EventCode`, optional `UMask`, `Counter`, `Unit`, `PerPkg`, and frequent `"Experimental": "1"`. `IRP` entries mostly use counters `0,1`; `M2M` entries use `0,1,2,3`. Event groups include IRP cache occupancy, coherent ops, FAF/P2P/snoop/transaction queues, egress credit stalls, M2M credit acquisition/occupancy by agent and transgress, bypass/direct-to-core/distress/ring usage, IMC read/write issue counters, prefetch CAM behavior, ring bounce/starvation, RxR/TxR ingress/egress queues, and CMS horizontal/vertical mesh traffic.

Dependencies are data-level rather than code-level: this file depends on perf’s PMU event JSON loader and whatever Snow Ridge X PMU unit naming expects for `IRP` and `M2M`. The path under `tools/perf/pmu-events/arch/x86/snowridgex/` is likely how perf associates these aliases with the CPU model’s generated event tables, but this chunk does not show the map file or generator.

Integration role: these definitions become user-facing perf aliases such as `UNC_I_CLOCKTICKS`, `UNC_M2M_IMC_READS.ALL`, or `UNC_M2M_TxR_HORZ_OCCUPANCY.AD_ALL`. The `EventCode`/`UMask` combinations are ABI-relevant for perf because incorrect encodings would program the wrong uncore counters. `BriefDescription` and `PublicDescription` also feed discoverability via event listing/help output.

Visible risks and data-quality issues:
- This is chunk `00001-of-00002`, ending mid-object, so the full JSON validity and trailing entries cannot be checked from this prompt.
- Several entries omit `UMask`; that may be intentional for whole-event encodings, but missing masks on otherwise mask-like groups should be reviewed, for example some `UNC_M2M_IMC_WRITES.*`, `RPQ_PROXY`, and `XPT_THRESH` entries.
- Hex formatting is inconsistent (`0x0F` vs `0x0f`, `0xE5` vs `0xe4`), usually harmless if parsed numerically but noisy for maintenance.
- Some descriptions appear copy-pasted incorrectly: `UNC_M2M_AG1_BL_CRD_ACQUIRED0.TGR6/TGR7` say transgress 4/5; some “Cycles ... Full” public descriptions say “Not Full”; `AKC` vertical entries describe AD/AK examples.
- Some aliases share identical encodings despite different names, such as `CH0_XPT` and `CH0_XPTUPI` in prefetch CAM demand merge/no-merge groups; this may be intentional aggregation or a duplicated mask.
- `UNC_M2M_RxR_OCCUPANCY.BL_CRD` uses `UMask: 0x20` while related BL credited masks elsewhere are commonly `0x40`, and `BL_ALL` is `0x44`; this visible inconsistency merits hardware-manual verification.

Study notes: treat this file as a declarative hardware event catalog. When editing, preserve exact event names and unit names because external perf users may rely on them. Validate changes with JSON parsing plus perf’s PMU event tooling, and review suspicious aliases against the Snow Ridge uncore PMU specification rather than “fixing” descriptions or masks by pattern alone.

### Chunk 2: `chunk-344bceb89480-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`

This chunk is the tail of a Linux `perf` PMU event definition JSON file for Snow Ridge x86 uncore interconnect monitoring. It defines event table entries consumed by perf’s PMU event tooling, mapping human-readable event names to hardware `EventCode`, `UMask`, counter availability, unit scope, and descriptions.

Important symbols are the `EventName` strings, which are the user-facing perf event identifiers. The visible entries cover mostly `M2M` uncore mesh-to-memory/interconnect events and later `UBOX` events. Major groups include `UNC_M2M_TxR_VERT_*` vertical-ring egress allocation, occupancy, NACK, and starvation events; `UNC_M2M_VERT_RING_*_IN_USE` ring utilization events for AD, AK, AKC, BL, IV, and TGC rings; write path events such as `UNC_M2M_WPQ_*` and `UNC_M2M_WR_TRACKER_*`; and UBOX events like `UNC_U_CLOCKTICKS`, `UNC_U_EVENT_MSG.*`, `UNC_U_LOCK_CYCLES`, `UNC_U_M2U_MISC*`, `UNC_U_RACU_DRNG.*`, and `UNC_U_RACU_REQUESTS`.

Configuration fields are regular perf PMU event metadata: `Counter` lists valid hardware counters, commonly `0,1,2,3` for `M2M`, `0,1` for `UBOX`, and `FIXED` for `UNC_U_CLOCKTICKS`; `EventCode` and `UMask` encode the hardware selector; `PerPkg: "1"` marks package-level scope; `Experimental: "1"` appears on most non-clocktick events; `Unit` selects the PMU unit namespace. Some events omit `PublicDescription`, relying only on `BriefDescription`.

Dependencies are data-driven rather than code-level. The file depends on perf’s pmu-events JSON schema and parser accepting string-valued hexadecimal fields and optional descriptive fields. Runtime use depends on Snow Ridge uncore PMU support exposing matching `M2M` and `UBOX` units/counters.

Its integration role is to make these hardware events available through perf event aliases for the Snow Ridge platform. The JSON entries are likely compiled or indexed by perf’s pmu-events build process into lookup tables used by `perf list` and event resolution.

Risks visible in this chunk are mostly data quality issues. Several descriptions appear copied with possible inaccuracies or typos, such as AKC descriptions saying “destined for the AD ring” or “Agent 0” where the event suffix is `AKC_AG1`, and ring descriptions containing awkward fragments like “We really have two rings in --”. The IV ring description references selecting `UP_EVEN`/`DN_EVEN`, but the visible IV event names are only `.UP` and `.DN`. Duplicate generic descriptions for mirror variants may make user interpretation harder. Since this is hardware ABI-facing metadata, changing `EventName`, `EventCode`, `UMask`, `Counter`, or `Unit` can break perf alias behavior or produce incorrect measurements.

Study notes: read these entries as declarative hardware counter aliases, not executable logic. The suffix convention encodes ring/channel/agent variants, while shared `EventCode` plus distinct `UMask` values separate subevents. For validation, focus on JSON structural correctness, uniqueness of `EventName`, consistency between names and descriptions, and whether `Counter` availability matches the PMU unit.
