# Chunk Research: chunk_557d492bd5a3_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Line range: 5327-10853

## Scope

This chunk is a middle slice of the Ice Lake Xeon uncore I/O PMU event catalog used by Linux `perf`. It contains JSON event-map entries for the `M2PCIe` unit, almost entirely under the `UNC_M2P_*` namespace. The visible range starts inside the object for `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR3` and ends inside the object for `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN`, so the range is not standalone valid JSON.

Within the requested lines there are 515 visible `EventName` fields, 515 `EventCode` fields, 510 `UMask` fields, 514 `BriefDescription` fields, and 388 `PublicDescription` fields. The missing first `BriefDescription` and the incomplete final `UMask`/`Unit` are boundary effects; other missing `PublicDescription` fields are real catalog sparseness in the visible objects.

## APIs And Data Defined

The chunk defines data consumed as perf event aliases, not callable code. Each event object maps a user-facing perf event name to raw PMU selector fields:

- `EventName`: the exported alias, for example `UNC_M2P_CLOCKTICKS`, `UNC_M2P_P2P_CRD_OCCUPANCY.ALL`, or `UNC_M2P_TxR_VERT_STARVED1.AKC_AG1`.
- `EventCode`: the raw event-select value, with values in this chunk including `0x01`, `0x14`-`0x19`, `0x23`-`0x25`, `0x2d`/`0x2D`, `0x32`-`0x49`, `0x82`-`0x9e`, `0xa0`-`0xbb`, `0xc0`, `0xd0`-`0xd7`, and `0xe0`-`0xe6`.
- `UMask`: sub-event selector bits for most events. Some base clock/source events omit it.
- `Counter`: mostly `0,1,2,3`, with a smaller set restricted to `0,1`.
- `Unit`: `M2PCIe` for complete objects in this chunk.
- `PerPkg`: `1` for package-scoped uncore counting.
- `Experimental`: `1` for nearly every complete event visible here, indicating the aliases are marked experimental.
- `BriefDescription` and optional `PublicDescription`: human-facing text shown by perf tooling and generated docs.

Major visible event families include:

- Agent transgress credit occupancy/acquisition for AD and BL traffic: `UNC_M2P_AG0_*` and `UNC_M2P_AG1_*`, split across numbered groups for transgress indices.
- General M2P and CMS clock ticks: `UNC_M2P_CLOCKTICKS` and `UNC_M2P_CMS_CLOCKTICKS`.
- Distress and ordering events: `UNC_M2P_DISTRESS_ASSERTED.*` and `UNC_M2P_EGRESS_ORDERING.*`.
- Horizontal ring usage by ring type and direction: `UNC_M2P_HORZ_RING_AD_IN_USE`, `AK_IN_USE`, `AKC_IN_USE`, `BL_IN_USE`, and `IV_IN_USE`.
- IIO and P2P credit transfer events, including local and remote dedicated/shared credit taken, returned, wait, occupancy, received, and reject events.
- Ring bounce, sink-starvation, and source-throttle events.
- Receive-side CMS events: `UNC_M2P_RxC_*` and `UNC_M2P_RxR_*` for cycles not empty, inserts, occupancy, bypass, busy starvation, and credit starvation.
- Stall events for missing horizontal transgress credits, partitioned by AD/BL, agent 0/1, and transgress number.
- Transmit-side CMS events: `UNC_M2P_TxC_*`, horizontal egress `UNC_M2P_TxR_HORZ_*`, and vertical egress `UNC_M2P_TxR_VERT_*` families for occupancy, inserts, cycles full/not-empty, NACKs, ADS used, bypass, and starvation.
- The first visible vertical ring usage event, `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN`, begins at the end of the chunk and continues after line 10853.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

1. Perf's PMU event tooling parses the JSON table for the `icelakex` architecture.
2. The event aliases become available to `perf list`, `perf stat`, and related tools for matching user-provided names.
3. When a user selects one of these aliases, perf resolves `EventCode`, `UMask`, unit, package-scope, and counter constraints into PMU programming parameters.
4. Kernel and userspace perf paths then program the matching uncore M2PCIe PMU counters and report counts.

The ordering in this JSON is mostly catalog organization by hardware block and event family. It is not algorithmic control flow, but duplicate or missing aliases affect lookup and generated event tables.

## State And Data Effects

The chunk itself has no mutable state. It describes hardware counter state that perf may later sample:

- All complete events target the `M2PCIe` uncore PMU unit and are package-level (`PerPkg: 1`).
- Most events can use counters `0,1,2,3`; P2P credit occupancy, TxC credit, and TxC cycles-not-empty events in this range are restricted to counters `0,1`.
- Event-code and umask combinations select different hardware accounting domains: transgress credit pools, CMS ingress/egress queues, horizontal and vertical mesh rings, IIO/UPI/P2P credit movement, distress assertion, starvation, bypass, NACK, and occupancy states.
- Aggregate masks such as `0x11` and `0x44` encode "All == Credited + Uncredited" style events in several RxR and TxR horizontal families. These are meaningful combined masks, not necessarily duplicates.
- Clock tick events and a few source/throttle or aggregate events omit `UMask`, so consumers must allow raw event aliases without a mask field.

## Dependencies

- The file is part of the Linux perf PMU event database under `tools/perf/pmu-events/arch/x86/icelakex/`.
- It depends on perf's JSON event parser and generated PMU event table pipeline accepting the standard fields used here: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, and descriptions.
- The semantics depend on Ice Lake Xeon uncore M2PCIe hardware. The JSON does not define the PMU implementation; it names hardware encodings documented elsewhere.
- Neighboring chunks of the same file provide the opening array/object context, preceding `UNC_M2P_AG0_AD_CRD_OCCUPANCY0` entries, following `UNC_M2P_VERT_RING_AD_IN_USE` entries, and the closing JSON syntax.
- Cross-file consumers include perf list/stat alias handling, generated C tables under `tools/perf/pmu-events`, and any scripts validating event-map JSON.

## Risks And Invariants

- This requested slice starts and ends mid-object. Chunk-local JSON validation will fail unless validation includes surrounding lines.
- `EventCode` casing is inconsistent for equivalent hex style in at least `0xAF` versus `0xaf` and `0x2D` versus `0x2d`. Numeric parsing should tolerate this, but string-based diffing or normalization checks may flag churn.
- Some descriptions appear copied or inconsistent with their event names. For example, `UNC_M2P_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` have descriptions mentioning transgress 4 and 5; `UNC_M2P_TxR_VERT_STARVED1.TGC` has AKC Agent 0 text despite the `TGC` suffix.
- `UNC_M2P_TxR_HORZ_STARVED.AD_ALL` and `.AD_UNCRD` both use `UMask: 0x1`, and `BL_ALL` and `BL_UNCRD` both use `UMask: 0x4`. This may be intentional hardware aliasing or a data issue; a merged review should compare adjacent architecture tables or vendor source data.
- Many objects intentionally lack `PublicDescription`, especially local/remote P2P and credit-transfer families. Tools must fall back to `BriefDescription`.
- Some events omit `UMask` entirely, including clock tick style events and `UNC_M2P_RxR_CRD_STARVED_1`. Consumers should not assume every event has both `EventCode` and `UMask`.
- The event family naming is highly regular. Manual edits risk breaking discoverability through small suffix mistakes such as `_0` versus `_1`, `AG0` versus `AG1`, `AD` versus `BL`, or horizontal versus vertical variants.
- All visible complete rows use `Experimental: 1`; changing that flag would alter how users interpret support stability.

## Unresolved Cross-Chunk References

- Lines before 5327 contain the `BriefDescription` and object start for the first visible event, plus earlier `UNC_M2P_AG0_AD_CRD_OCCUPANCY0` transgress entries.
- Lines after 10853 contain the remainder of `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN`, additional vertical ring in-use variants, and the rest of the JSON file.
- Whole-file validation is needed to confirm there are no duplicate `EventName` aliases, malformed trailing commas, or schema inconsistencies outside this slice.
- Hardware-accurate verification of suspicious descriptions and duplicate masks requires comparison with adjacent x86 architecture PMU event files or the authoritative Intel uncore event source.
- The exact perf code paths that parse this JSON and generate runtime tables are outside this chunk, so parser tolerance for missing `PublicDescription`, missing `UMask`, and hex-case variation is inferred from the standard perf PMU event schema rather than proven locally.
