# Chunk Research: chunk_36b4ae63d19e_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`  
Line range: 1-5928

## Scope

This chunk is the opening portion of the Cascade Lake Xeon uncore cache PMU event table used by Linux `perf`. The full source is a JSON array with 1,203 event descriptor objects; this chunk covers the array start and the first 551 visible `EventName` fields, but the requested line range ends inside the descriptor for `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`.

The visible data is almost entirely `CHA` unit event metadata for the cache/home-agent mesh stop. It starts with derived high-level LLC miss/reference aliases, then lists many `UNC_CHA_*` raw uncore events covering CMS agent credits, core snoops, directory and LLC behavior, IODC, PMM memory-mode conflicts, request queues, ring ingress/egress, snoop responses, TOR inserts/occupancy, and horizontal/vertical transgress (`TxR`) queue conditions.

## APIs And Data Shape

There are no callable APIs or functions in this chunk. The effective API is declarative data consumed by perf's PMU event tooling:

- Each object describes one perf event exposed for the Cascade Lake Xeon model directory.
- Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, and `PerPkg`.
- `Unit` is consistently `CHA` in this range, making these events package-scoped CHA uncore events.
- `Counter` is normally `0,1,2,3`, indicating the usable counter set for the CHA PMU.
- `PerPkg` is `1`, so perf should aggregate/interpret these as package-level events rather than per-core CPU events.
- Many entries carry `Experimental: 1`, which is part of the event metadata surfaced by the generated perf tables.
- A few high-level aliases at the beginning include `Filter` values such as `config1=...`; the streaming-store aliases also include `ScaleUnit: 64Bytes`.

Prominent event families visible in this chunk include:

- `LLC_MISSES.*` and `LLC_REFERENCES.*` aliases derived from `UNC_CHA_TOR_INSERTS.IA_MISS`.
- `UNC_CHA_AG{0,1}_{AD,BL}_CRD_{ACQUIRED,OCCUPANCY}` transgress credit counters.
- `UNC_CHA_CORE_PMA`, `UNC_CHA_CORE_SNP`, `UNC_CHA_DIR_*`, `UNC_CHA_HITME_*`, `UNC_CHA_LLC_LOOKUP`, `UNC_CHA_LLC_VICTIMS`, `UNC_CHA_REQUESTS`, `UNC_CHA_SNOOPS_SENT`, and snoop-response families.
- `UNC_CHA_RxC_*` ingress/request-queue insert, reject, retry, and occupancy families.
- `UNC_CHA_RxR_*` ring receive/bypass/starvation/occupancy families.
- `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*` families for transaction-ordering-resource allocation and occupancy.
- `UNC_CHA_TxR_HORZ_*`, `UNC_CHA_TxR_VERT_ADS_USED.*`, and `UNC_CHA_TxR_VERT_BYPASS.*` transgress egress/ring families.

## Control Flow

This chunk has no executable control flow. Runtime behavior is data-driven:

1. During the perf build, `tools/perf/pmu-events/jevents.py` reads JSON event files under `tools/perf/pmu-events/arch/<arch>/<model>/`.
2. The x86 `mapfile.csv` maps Cascade Lake Xeon model identifiers to the `cascadelakex` event directory.
3. `jevents.py` converts this JSON metadata into generated C tables in `pmu-events.c`.
4. Perf's PMU/event lookup code uses those generated tables to map event names, event codes, unit masks, config filters, package scope, descriptions, and units into user-visible event aliases and encodings.

Within this chunk, ordering is simple array order. There is no branching or inheritance inside the JSON, but event families are represented as repeated objects that share an `EventCode` and differ by `EventName` suffix and `UMask`.

## State And Invariants

The source file itself is static metadata. Its important state is the integrity of each descriptor and the consistency of repeated families:

- `EventCode` plus `UMask` is the hardware selector pair for most raw events. For example, the first TOR alias group and the later `UNC_CHA_TOR_INSERTS.*` family share `EventCode: 0x35` with different masks and optional `Filter` constraints.
- `Filter` values encode extra `config1` qualifiers for derived LLC and streaming-store aliases. These are not free-text comments; they become perf event configuration fields.
- `Experimental: 1` appears on most low-level CHA rows in the chunk, but not all user-facing aliases. Tooling and generated output must preserve this flag.
- Repeated suffix sets encode hardware dimensions. Examples include `TGR0` through `TGR5`, virtual-network/reject reasons such as `AD_REQ_VN0`, `BL_WB_VN0`, `IV_NON_UPI`, and ring/agent dimensions such as `AD_AG0`, `AD_AG1`, `AK_AG0`, `BL_AG1`.
- Some aggregate masks intentionally combine lower-level states, such as `UNC_CHA_TOR_INSERTS.ALL` using `UMask: 0xff` and local/remote or hit/miss aggregate entries using mask combinations.
- Descriptions are part of the user-visible perf metadata. Spelling, punctuation, and duplicated phrases may look cosmetic but can affect generated table tests or documentation comparisons.

The chunk contains 550 complete event objects ending at `UNC_CHA_TxR_VERT_BYPASS.IV` on line 5918. It then starts one additional object for `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`, but line 5928 stops before that object's closing brace and comma.

## Dependencies

Direct data consumers and surrounding files visible from this repository include:

- `sources/linux/tools/perf/pmu-events/jevents.py`, which parses PMU JSON and emits generated C event tables.
- `sources/linux/tools/perf/pmu-events/Build`, which wires `jevents.py` into the perf build and generated `pmu-events.c` flow.
- `sources/linux/tools/perf/pmu-events/README`, which documents the JSON plus mapfile model.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv`, which maps Cascade Lake Xeon CPU IDs to the `cascadelakex` model directory.
- Sibling Cascade Lake Xeon JSON files such as `cache.json`, `uncore-memory.json`, `uncore-interconnect.json`, `uncore-io.json`, `uncore-power.json`, `clx-metrics.json`, and `metricgroups.json`, which together form the model's event and metric set.
- Perf runtime code that consumes generated event tables, including `tools/perf/util/pmu.c` and headers under `tools/perf/pmu-events/`.

Schema expectations are implicit in perf's PMU event JSON parser rather than declared in this file. Field names such as `EventName`, `EventCode`, `UMask`, `Unit`, `BriefDescription`, `PublicDescription`, `Filter`, `ScaleUnit`, `Counter`, `PerPkg`, and `Experimental` must remain compatible with that parser.

## Risks And Maintenance Notes

The requested chunk is not standalone valid JSON because it ends inside an object. Whole-file parsing must use the full `uncore-cache.json`, not this line slice.

Manual edits are high-risk because most rows are hardware encodings. Changing an `EventCode`, `UMask`, `Filter`, or suffix can silently point a perf alias at a different uncore signal.

Many families are repetitive and easy to damage with copy/paste edits. The repeated dimensions (`AG0/AG1`, `AD/AK/BL/IV`, `TGR0..TGR5`, queue numbers, reject reasons, hit/miss/local/remote variants) should be checked as sets, not just as individual rows.

Some descriptions appear inconsistent with names or codes. For example, `UNC_CHA_TxR_VERT_BYPASS.*` rows use the brief text `CMS Vertical ADS Used`, while their public description says they count packets bypassing vertical egress. These may be inherited vendor strings, but they are worth preserving or validating against source material before "cleaning up."

The early user-facing LLC aliases depend on `Filter` values in addition to `EventCode` and `UMask`. Dropping the `Filter` field would make them broader TOR insert events rather than the intended MMIO/uncacheable/streaming-store aliases.

`ScaleUnit: 64Bytes` on streaming-store reference aliases changes how consumers understand the count. Similar scale metadata may appear in later chunks and should be merged consistently.

Because the file is part of a model directory, changes can interact with metrics in `clx-metrics.json` and `metricgroups.json` if those metrics refer to these event names.

## Unresolved Cross-Chunk References

The `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0` object begins at line 5919 and is incomplete at line 5928. Its closing fields and following sibling events are in the next chunk.

The rest of the `UNC_CHA_TxR_VERT_CYCLES_FULL` family is outside this range. Event names visible immediately after the boundary include `AD_AG1`, `AK_AG0`, `AK_AG1`, `BL_AG0`, `BL_AG1`, and `IV`, so whole-family validation requires the next chunk.

Later chunks are needed to cover remaining vertical transgress families, any non-CHA or later uncore-cache event families, the final array closing bracket, and whole-file JSON validity.

Whole-file research should verify whether any metrics in `clx-metrics.json` reference event names defined in this chunk, especially the derived `LLC_MISSES.*`, `LLC_REFERENCES.*`, `UNC_CHA_TOR_INSERTS.*`, and `UNC_CHA_TOR_OCCUPANCY.*` families.
