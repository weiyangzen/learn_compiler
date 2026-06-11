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
