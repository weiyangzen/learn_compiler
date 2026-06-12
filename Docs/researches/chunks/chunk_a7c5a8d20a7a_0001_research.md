# Chunk Research: chunk_a7c5a8d20a7a_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`
Line range: 1-6248

## Scope And Role

This chunk is the opening and largest portion of the Snow Ridge X uncore interconnect PMU event table. It is declarative JSON data consumed by Linux `tools/perf/pmu-events`, not executable code. Each object describes one named perf event and the hardware selector metadata needed to program the associated uncore PMU.

Lines 1-6248 begin at the JSON array opener and contain 598 visible `EventName` fields. Of those, 73 complete descriptors belong to the `IRP` unit and 524 complete descriptors belong to the `M2M` unit before the chunk boundary. The final visible `EventName`, `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0`, is only partially present because the chunk ends at its `PublicDescription`; its `UMask`, `Unit`, object close, and family continuation are in the next chunk.

## APIs And Data Contracts

The API surface is the perf PMU event descriptor schema:

- `EventName` is the symbolic event alias exposed to perf users, such as `UNC_I_CLOCKTICKS`, `UNC_I_COHERENT_OPS.RFO`, or `UNC_M2M_TxR_HORZ_OCCUPANCY.BL_CRD`.
- `Unit` maps the descriptor to an uncore PMU block. This chunk covers `IRP` and `M2M`; later lines outside this range add `UBOX`.
- `EventCode` is the hardware event select value, represented as a hex string.
- `UMask` is the subevent selector mask. Most multi-entry families share an `EventCode` and distinguish subevents by `UMask`.
- `Counter` constrains usable counters. All visible `IRP` entries use `0,1`; visible `M2M` entries use `0,1,2,3`, including the partial boundary object's `Counter` field.
- `PerPkg: "1"` marks package-scoped uncore events.
- `BriefDescription` and optional `PublicDescription` provide perf help text. Some events have only terse internal-looking descriptions; others explain queue, credit, ring, or transaction semantics.
- `Experimental: "1"` appears on 584 visible lines in this range and covers most descriptors. Some stable-looking events omit it, including several basic IRP counters.

No derived metric fields are present in this chunk. There are no `MetricName`, `MetricExpr`, `ScaleUnit`, `MSRIndex`, `MSRValue`, `Filter`, or edge/invert flags visible here. No `Deprecated` fields appear in lines 1-6248.

## Event Families Covered

### IRP Events, Lines 1-729

The `UNC_I_*` records describe inbound request pipeline and I/O request path behavior:

- Total cache/request occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.*` splits any-source, snoop, and coherent-memory traffic.
- Clock and queue pressure: `UNC_I_CLOCKTICKS`, `UNC_I_FAF_FULL`, `UNC_I_FAF_INSERTS`, `UNC_I_FAF_OCCUPANCY`, `UNC_I_FAF_TRANSACTIONS`, and `UNC_I_IRP_ALL.*`.
- Coherent operations: `UNC_I_COHERENT_OPS.*` covers CLFLUSH, PCI-to-modified, RFO, and WbMtoI classes.
- Miscellaneous fast/slow path state: `UNC_I_MISC0.*` and `UNC_I_MISC1.*` expose fast requests/rejects/transfers, secondary inserts, prefetch ack hints, lost forwards, and slow state handling.
- Peer-to-peer traffic: `UNC_I_P2P_INSERTS`, `UNC_I_P2P_OCCUPANCY`, and `UNC_I_P2P_TRANSACTIONS.*` split completions, local/remote traffic, target matches, messages, reads, and writes.
- Snoop and transaction classes: `UNC_I_SNOOP_RESP.*` covers hit/miss/snoop response variants; `UNC_I_TRANSACTIONS.*` covers atomic, other, write, and write-prefetch transactions.
- Transmit-side queues and stalls: `UNC_I_TxC_*`, `UNC_I_TxR2_*`, and `UNC_I_TxS_*` describe BL/AK transmit cache inserts, occupancy/full cycles, AD/BL credit stalls, outbound data inserts, and outbound request occupancy.

### M2M Events, Lines 730-6248

The `UNC_M2M_*` records dominate this chunk and describe Common Mesh Stop / mesh-to-memory interconnect behavior:

- Agent credit acquisition and occupancy: `AG0`/`AG1`, `AD`/`BL`, `CRD_ACQUIRED`, and `CRD_OCCUPANCY` families enumerate target groups. Target-group suffixes are not strictly lexical in file order; for example `TGR10` can appear before `TGR8` and `TGR9`.
- Bypass and direct routing state: `BYPASS_M2M_EGRESS`, `BYPASS_M2M_INGRESS`, and `DIRECT2CORE_*` families expose bypass attempts, overrides, and direct-to-core not-taken reasons.
- Distress, ordering, and external signals: `DISTRESS_ASSERTED.*`, `EGRESS_ORDERING.*`, `MISC_EXTERNAL.*`, and `PKT_MATCH.*` encode M2M-level flow-control and packet-matching conditions.
- Ring utilization and blockage: `HORZ_RING_*_IN_USE`, `VERT_RING_*_IN_USE` later in the full file, `RING_BOUNCES_*`, `RING_SINK_STARVED_*`, and `RING_SRC_THRTL` split AD, AK, AKC, BL, IV, and TGC traffic over horizontal/vertical ring directions and even/odd sides.
- Memory channel traffic: `IMC_READS.*`, `IMC_WRITES.*`, `RPQ_NO_REG_CRD.*`, `RPQ_NO_SPEC_CRD.*`, and related queue-credit events expose read/write and queue credit pressure by channel or traffic class.
- Prefetch CAM state: `PREFCAM_*` families cover full/non-empty cycles, inserts, occupancy, deallocations, demand drops/merge/no-merge outcomes, response misses, CIS drops, and detailed per-channel drop reasons.
- Receive-side state: `RxC_*`, `RxR_BUSY_STARVED.*`, `RxR_BYPASS.*`, `RxR_CRD_STARVED.*`, `RxR_INSERTS.*`, and `RxR_OCCUPANCY.*` describe receive cache/router fullness, occupancy, inserts, bypasses, and credit starvation by traffic type.
- Stall and target credits: `STALL0_NO_TxR_HORZ_CRD_*`, `STALL1_NO_TxR_HORZ_CRD_*`, `TGR_AD_CREDITS`, and `TGR_BL_CREDITS` report horizontal transmit-router credit stalls and target-group credit status.
- Tracker and transmit-cache state: `TRACKER_*`, `TxC_AD_*`, `TxC_AK*`, and `TxC_BL*` cover tracker full/non-empty/occupancy/inserts, AD/AK/AKC/BL transmit cache credits, full/non-empty cycles, inserts, no-credit cycles, and stalled cycles.
- Transmit-router state: `TxR_HORZ_*` families cover horizontal ads-used, bypass, full/non-empty cycles, inserts, nacks, occupancy, and starvation. `TxR_VERT_*` begins vertical ads-used, bypass, full/non-empty cycles, and inserts families; it continues past the chunk boundary.

## Control Flow Implied By The Data

There is no local control flow. Runtime behavior is data-driven by external perf tooling:

1. The PMU event generator parses the complete JSON array for the Snow Ridge X architecture.
2. It converts each descriptor into generated event tables keyed by `EventName` and grouped by `Unit`.
3. When a perf user requests a named event, perf resolves `EventCode`, `UMask`, `Unit`, and flags into the hardware config accepted by the matching uncore PMU driver.
4. Counter scheduling must honor the `Counter` list; invalid counter selection can cause scheduling conflicts or event rejection.
5. `PerPkg` controls package-level uncore scoping and aggregation rather than per-core/per-thread measurement.
6. `Experimental` affects documentation and event maturity expectations, but the descriptor still exists as a selectable event unless filtered by tooling policy.

## State Represented

This chunk models hardware performance state rather than mutable software state:

- IRP state: outstanding coherent-memory reads/writes, FAF occupancy/inserts, peer-to-peer requests, coherent operation classes, snoop responses, write/atomic transaction classes, outbound requests, and IRP transmit queue stalls.
- M2M state: CMS agent credit pressure, target-group AD/BL credit usage, bypass routing, direct-to-core decisions, memory channel reads/writes, prefetch CAM pressure, receive cache/router occupancy, horizontal and vertical ring pressure, transmit cache occupancy, transmit-router nacks/starvation, and no-credit stall reasons.
- Metadata state: package scope, counter constraints, experimental classification, event-code/mask mappings, and descriptive text used by perf documentation/help output.

## Dependencies And Integration Points

- The file depends on the implicit `tools/perf/pmu-events` JSON schema and on generator code elsewhere in the Linux source tree.
- Hardware meanings depend on Intel Snow Ridge uncore PMU documentation and on the Linux perf uncore PMU drivers that interpret the `IRP` and `M2M` units.
- Other JSON files in the same architecture directory provide additional PMU event domains. This file is one input to a larger generated event table for `snowridgex`.
- Many families share a single `EventCode` across multiple subevents. Consumers must preserve `UMask` and should not deduplicate by event code or family prefix alone.
- The full file is required for valid JSON parsing. Lines 1-6248 alone are not a standalone JSON document because the file continues through line 7419.

## Risks And Edge Cases

- The chunk ends in the middle of `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0`. Chunk-level tools must not treat the last visible record as complete; `UMask` and `Unit` are outside the requested range.
- Because the boundary object lacks its closing fields in this chunk, unit counts based only on visible `Unit` lines report 524 complete `M2M` unit assignments, while visible `EventName` lines show 525 `M2M` names.
- `EventCode`, `UMask`, `Counter`, `PerPkg`, and flags are strings, not numeric JSON values. Consumers need schema-aware parsing.
- Most entries are experimental. Filtering out experimental records would remove nearly all coverage from this chunk.
- Descriptions are highly repetitive and sometimes terse or internally named, increasing the risk of copy/paste mistakes that schema validation will not catch.
- Event family ordering is hardware/logical rather than pure lexical order; scripts that infer ranges from sorted suffixes can mishandle groups such as `TGR10`, `TGR8`, `TGR9`.
- Mixed naming conventions appear in event names, including camel-case fragments such as `BYPASS_M2M_EGRESS` descriptions derived from `BYPASS_M2M_Egress` wording, `RxC`, `TxR`, `AKC`, and suffixed `_1` families.
- Ring direction, agent, channel, and traffic-class suffixes carry topology-specific meaning. Collapsing suffixes like `AD_AG0`, `BL_UNCRD`, `DN_EVEN`, or `CMS1` would lose important measurement semantics.

## Unresolved Cross-Chunk References

- `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0` starts in this chunk and is completed on lines 6249-6251 in the next chunk.
- The rest of the `UNC_M2M_TxR_VERT_INSERTS0` family, including `BL_AG1` and `IV_AG0`, continues after line 6248.
- Additional `M2M` vertical transmit-router, vertical ring, write-tracker, and later `UBOX` families are outside this chunk.
- The closing JSON array and full-file validity can only be verified with the remaining chunk covering lines 6249-7419.
