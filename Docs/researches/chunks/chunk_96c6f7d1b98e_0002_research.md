# Chunk Research: chunk_96c6f7d1b98e_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`
Line range: 5274-8543

## Scope

This chunk is the final portion of the Snow Ridge X uncore cache PMU event JSON file. It is not executable code; it is a JSON event catalog consumed by Linux perf's PMU event tooling to expose named uncore CHA events and their raw encodings.

The range starts in the middle of an existing event object: lines 5274-5275 only show the trailing `UMask` and `Unit` for the previous `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF` object whose `EventName` and descriptions are above this chunk. The first complete event in this chunk is `UNC_CHA_TOR_INSERTS.IA_MISS_DRDPTE` at lines 5278-5286. The file ends in this chunk with `UNC_CHA_XPT_PREF.SENT1` and the closing JSON array bracket at line 8543.

## APIs And Exported Surface

The exported surface is the set of perf event aliases defined by `EventName`. Each JSON object maps a public named event to PMU encoding fields and descriptive metadata. There are no functions, structs, classes, local variables, callbacks, or runtime APIs in this chunk.

Common fields visible in this chunk:

- `EventName`: the perf-visible alias, all under the `UNC_CHA_*` namespace.
- `EventCode`: the raw CHA uncore event selector.
- `UMask`: the raw unit-mask / extended selector when present.
- `Counter`: almost always `0,1,2,3`, indicating valid CHA counters.
- `Unit`: always `CHA`, binding these aliases to the CHA uncore PMU.
- `PerPkg`: usually `1`, marking package-scoped aggregation semantics.
- `Experimental`: present on many lower-level or less user-stable events.
- `BriefDescription` and `PublicDescription`: user-facing descriptions surfaced by perf tooling and documentation generation.

Major event families in the chunk:

- `UNC_CHA_TOR_INSERTS.*` at lines 5278-5825: TOR insertion counts, continuing the family from the previous chunk. This range covers IA miss variants, IA RFO/writeback/write-combining variants, IO hit/miss/opcode variants, interrupt/PRQ filters, locality filters, memory-type filters, and opcode match filters.
- `UNC_CHA_TOR_OCCUPANCY.*` at lines 5828-6582: TOR occupancy events with largely parallel qualifiers to `TOR_INSERTS`, including IA/IO hit and miss forms, opcode classes, locality filters, memory-type filters, and PRQ filters.
- `UNC_CHA_TxR_HORZ_*` at lines 6584-7319: horizontal CMS/ring transmit-resource events for address/data (`AD`), data (`BL`), acknowledgment (`AK`/`AKC`), invalidation (`IV`), credited and uncredited traffic, bypass, full/not-empty cycles, inserts, NACKs, occupancy, and injection starvation.
- `UNC_CHA_TxR_VERT_*` at lines 7321-8063: vertical CMS/ring resource events, split by agent 0/1 and by subchannels such as `AD`, `AK`, `AKC`, `BL`, `IV`, and `TGC`. These include address/data slots used, bypass, full/not-empty cycles, inserts, NACKs, occupancy, and starvation.
- `UNC_CHA_VERT_RING_*_IN_USE.*` at lines 8066-8305: vertical ring usage cycle events for `AD`, `AKC`, `AK`, `BL`, `IV`, and `TGC`, with up/down and even/odd qualifiers where applicable.
- `UNC_CHA_WB_PUSH_MTOI.*` at lines 8308-8327: writeback push destination events for LLC versus memory.
- `UNC_CHA_WRITE_NO_CREDITS.MC*` at lines 8330-8475: iMC write-credit-empty events for memory-controller filters `MC0` through `MC13`.
- `UNC_CHA_XPT_PREF.*` at lines 8478-8541: XPT prefetch sent/drop events, split by path/index 0/1 and by no-credit or conflict drop reason.

## Control Flow

There is no runtime control flow in this chunk. Its effective "flow" is data-driven:

1. Perf's event-generation tools parse the JSON array.
2. Each event object becomes a named PMU event entry for Snow Ridge X.
3. At runtime, perf resolves a user-facing `EventName` alias to an `EventCode`, optional `UMask`, and target PMU `Unit`.
4. The kernel/perf PMU programming path uses those encodings to configure CHA counters.

Within the file, ordering is mostly by event family and hardware event code. `TOR_INSERTS` uses event code `0x35`; `TOR_OCCUPANCY` uses `0x36`; horizontal transmit-resource families use `0xA0` through `0xA7`; vertical transmit-resource families use `0x90` through `0x9E`; vertical ring-in-use families use `0xB0` through `0xB5`; `WB_PUSH_MTOI` uses `0x56`; `WRITE_NO_CREDITS` uses `0x5A`; and `XPT_PREF` uses `0x6f`.

## State And Data Model

This chunk defines no mutable software state. It models hardware-observable CHA state as counter event aliases.

The TOR entries count either successful TOR inserts or TOR occupancy for qualified transaction classes. Qualifiers include requester domain (`IA`, `IO`, IRQ, PRQ), cache outcome (`HIT`, `MISS`), operation type (`CRD`, `DRDPTE`, `DRD_OPT`, `RFO`, `WCIL`, `WIL`, `ITOM`, `PCIRDCUR`, writebacks), locality (`LOC_*`, `LOCAL_TGT`), memory target (`DDR`, `NEARMEM`, `NOT_NEARMEM`), and special opcode matching (`MATCH_OPC`, `PREMORPH_OPC`).

The transmit-resource sections model ring/CMS pipeline state. Horizontal events use shared channel classes such as `AD_ALL`, `AD_CRD`, `AD_UNCRD`, `BL_ALL`, `BL_CRD`, `BL_UNCRD`, `AK`, `AKC_UNCRD`, and `IV`. Vertical events use agent-qualified channel names such as `AD_AG0`, `AD_AG1`, `AK_AG0`, `AK_AG1`, `BL_AG0`, `BL_AG1`, `IV_AG0`, `IV_AG1`, and `AKC_AG0/1`.

The vertical ring-in-use events count cycles where ring traffic is present at a ring stop. Their descriptions encode topology assumptions: two rings for most directions, side-dependent interpretation of up/down, first-half versus second-half CBo placement, and even/odd ring monitoring. `IV` is described as a single ring, so its event names expose only `UP` and `DN`.

The memory-controller credit events expose per-controller filters. `MC0` through `MC7` have explicit power-of-two `UMask` values from `0x1` through `0x80`; `MC8` through `MC13` appear without visible `UMask` fields in this chunk, which may rely on generated defaults, schema-specific interpretation, or may need validation against the upstream source/generator.

## Dependencies

- The file depends on perf's PMU event JSON schema and parser/generator. Field names such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `PerPkg`, `Experimental`, and description fields must remain compatible with perf tooling.
- Semantics depend on the Snow Ridge X uncore CHA hardware event specification. The JSON itself does not define what individual raw `UMask` bitfields mean beyond the descriptions.
- Runtime use depends on the Linux perf uncore PMU support for CHA units and on the platform exposing the matching PMUs.
- Several descriptions use architecture-specific terms that are not defined in this chunk, including TOR, CHA/CBo, LLC, SF, CMS, AD/AK/AKC/BL/IV/TGC rings, PRQ, IOSF, XPT, iMC, and near-memory filters.
- The chunk is part of one larger JSON array. Validity depends on the preceding objects and the closing array syntax matching the rest of the file.

## Risks And Failure Modes

- The chunk starts mid-object. A per-chunk parser that expects line 5274 to begin a complete JSON object will misinterpret the first two lines; the complete `IA_MISS_CRD_PREF` event must be recovered from the previous chunk.
- Event metadata is raw-hardware sensitive. A wrong `EventCode`, `UMask`, `Unit`, or `Counter` silently points perf users at the wrong counter behavior.
- Some aliases intentionally share or closely mirror encodings. For example, `IA_MISS_FULL_STREAMING_WR` and `IA_MISS_WCILF` both use the same visible `UMask` pattern, and `IA_MISS_PARTIAL_STREAMING_WR` mirrors `IA_MISS_WCIL`; the occupancy family repeats the same alias pattern. Merged documentation should treat these as aliases/semantic synonyms unless the hardware spec says otherwise.
- Several filter-style events in the TOR families appear without a visible `UMask`, including `ISOC`, `LOCAL_TGT`, `MATCH_OPC`, `MISS`, `MMCFG`, `NEARMEM`, `NONCOH`, `NOT_NEARMEM`, and `PREMORPH_OPC` in `TOR_INSERTS`, plus comparable `TOR_OCCUPANCY` filters. These may be valid schema entries, but they are high-value validation targets because missing `UMask` can produce unusable or over-broad aliases.
- `UNC_CHA_WRITE_NO_CREDITS.MC8` through `.MC13` also lack visible `UMask` values, unlike `.MC0` through `.MC7`. This asymmetry should be checked against the source data or generator expectations.
- Many entries are marked `Experimental`. Tooling and user documentation should avoid assuming long-term stable semantics for those aliases.
- Descriptions contain duplicated wording, inconsistent capitalization, and suspicious text fragments such as `Dropped (on 0?)`, `Dropped (on 1?)`, and a `TGC` starvation entry whose brief description says `AKC - Agent 0`. These are documentation-quality risks and may indicate generated-source quirks.
- The file terminates in this chunk. Any later appended events must preserve valid JSON array structure and the final closing bracket.

## Unresolved Cross-Chunk References

- The preceding chunk is required to reconstruct the full event object that ends at lines 5274-5275 and to understand the earlier `TOR_INSERTS.IA_MISS_*` sequence.
- Earlier lines contain the start of the JSON array, file-level context, and all event families before the middle of `TOR_INSERTS`.
- Hardware definitions for raw `UMask` bit fields, extended opcode matching, ring topology, and memory-controller mapping are outside this file.
- Perf generator scripts and downstream generated C tables are outside this chunk, so this analysis cannot confirm exactly how entries without `UMask` are encoded after generation.
- Platform/kernel support for Snow Ridge X CHA PMUs is outside this JSON catalog and must be checked elsewhere when validating whether these aliases are actually usable at runtime.
