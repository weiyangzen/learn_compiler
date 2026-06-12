# Chunk Research: chunk_493b61275c79_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Line range: 5372-10337

## Scope

This chunk is a middle slice of the Ice Lake Xeon uncore cache PMU event table used by Linux perf's PMU events infrastructure. It is declarative JSON data, not executable code. The visible records describe `UNC_CHA_*` events for the CHA uncore unit: writeback queue rejects, CMS transgress ingress and horizontal egress activity, snoop filter and snoop response activity, transgress-credit stalls, and a large set of Table of Requests (TOR) insert and occupancy filters.

The requested line range is not a standalone JSON fragment. It starts inside the `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY` object at its `EventName` field; that object's `BriefDescription`, `Counter`, and `EventCode` fields are immediately before line 5372. It ends inside the `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` object at its `EventName` field; that object's `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit` fields continue after line 10337. Within the requested span, 463 `EventName` fields are visible.

## APIs And Data Defined

- The API surface is a list of perf event definitions consumed by the PMU event table generator and by `perf list`/event lookup paths. Each object names an event through `EventName` and supplies encoding fields such as `EventCode`, `UMask`, `Counter`, `Unit`, and optional descriptive metadata.
- All visible complete events target `Unit: "CHA"` and are mostly package-scoped with `PerPkg: "1"`. Many entries are also marked `Experimental: "1"`, which tells consumers and users that the event is less stable or less generally documented.
- Common fields in this chunk are `BriefDescription`, `PublicDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `UMask`, and `Unit`. No `MetricName`, `MetricExpr`, `ScaleUnit`, `Filter`, `EdgeDetect`, `Invert`, or `SampleAfterValue` fields are visible in the requested range.
- General-purpose CHA counters are represented as `Counter: "0,1,2,3"` for most count events. TOR occupancy events use `Counter: "0"`, reflecting a narrower counter constraint for those encodings.
- `EventCode` values identify the underlying CHA event selector, while `UMask` values select subevents. Simple packet classes use small masks such as `0x1`, `0x2`, `0x4`, `0x8`, `0x10`, `0x40`, and `0x80`; TOR filters use extended masks such as `0xc817fe01`, `0xc8668601`, and related values that encode request source, opcode, hit/miss state, target locality, and memory type.

Major visible event families:

- `UNC_CHA_RxC_WBQ1_REJECT.*` (`EventCode: 0x29`): tail of WBQ reject set 1, including LLC/snoop-filter way conflict, LLC victim, physical-address match, snoop-filter victim, and generic victim cases.
- `UNC_CHA_RxR_BUSY_STARVED.*`, `UNC_CHA_RxR_CRD_STARVED.*`, `UNC_CHA_RxR_BYPASS.*`, `UNC_CHA_RxR_INSERTS.*`, and `UNC_CHA_RxR_OCCUPANCY.*`: CMS transgress ingress starvation, credit starvation, bypass, allocation, and occupancy events. Subevents split AD/BL credited and uncredited traffic plus AK, AKC, IFV, and IV classes.
- `UNC_CHA_SF_EVICTION.*`: snoop filter capacity evictions for E, M, and S state entries.
- `UNC_CHA_SNOOPS_SENT.*`: all, local, remote, broadcast, and directed snoops issued by the home agent.
- `UNC_CHA_SNOOP_RESP.*` and `UNC_CHA_SNOOP_RESP_LOCAL.*`: snoop response classes including `RSPI`, `RSPS`, `RSPIFWD`, `RSPSFWD`, `RSPWB`, `RSPFWD`, `RSPFWDWB`, and conflict responses.
- `UNC_CHA_SNOOP_RSP_MISC.*`: miscellaneous partial-data and M-to-I snoop response classes. Several entries here have only brief descriptions and encoding fields, without `PublicDescription`.
- `UNC_CHA_STALL0_NO_TxR_HORZ_CRD_*` and `UNC_CHA_STALL1_NO_TxR_HORZ_CRD_*`: cycles stalled waiting for horizontal transgress credits, split by AD/BL agent, agent 0/1, and TGR index. The `STALL0` events cover TGR0-TGR7; the `STALL1` events cover TGR8-TGR10.
- `UNC_CHA_TOR_INSERTS.*` (`EventCode: 0x35`): TOR insertion counts across broad classes (`ALL`, `HIT`, `MISS`, `IA`, `IO`, `DDR`, `PMM`, local/remote target) and detailed IA/IO opcode and memory-target filters.
- `UNC_CHA_TOR_OCCUPANCY.*` (`EventCode: 0x36`): per-cycle accumulation of matching TOR entries for a parallel set of filters. These entries use `Counter: "0"` and many share the same extended `UMask` values as corresponding TOR insert events.
- `UNC_CHA_TxR_HORZ_ADS_USED.*`, `UNC_CHA_TxR_HORZ_BYPASS.*`, `UNC_CHA_TxR_HORZ_CYCLES_FULL.*`, and the beginning of `UNC_CHA_TxR_HORZ_CYCLES_NE.*`: CMS horizontal egress anti-deadlock slot use, bypass, full cycles, and not-empty cycles.

## Control Flow

There is no runtime control flow in this chunk. The flow is data-driven:

1. The perf PMU events build tooling reads this JSON file as part of the x86 Ice Lake Xeon event database.
2. Each JSON object is converted into generated C tables or runtime event descriptors.
3. Perf resolves user-facing event names such as `unc_cha_tor_inserts.ia_miss_drd` or their generated aliases to the encoded `EventCode`/`UMask`/counter/unit tuple.
4. At measurement time, perf programs the CHA uncore PMU counter for the selected package/CHA scope and reports the resulting hardware count or occupancy accumulation.

The event families encode relationships that perf itself does not execute as logic. For example, `*_ALL` subevents often document that they are the sum of credited and uncredited forms, and TOR insert and TOR occupancy events intentionally mirror many filter names while differing in event code and counter availability.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The data affects how perf configures uncore PMU MSRs/registers for the CHA unit. Incorrect `EventCode`, `UMask`, `Counter`, or `Unit` data would cause perf to program the wrong hardware event, reject a valid event, or allow an event on an unsupported counter.
- `PerPkg: "1"` affects aggregation semantics: these events are package-level CHA uncore events, not per-thread architectural counters.
- `Experimental: "1"` is part of user-facing state in the event catalog. It can affect documentation, filtering, or expectations about event stability.
- TOR insert events count successful TOR allocations matching a filter. TOR occupancy events accumulate matching valid TOR entries each cycle, so users must interpret them as occupancy/cycle-style quantities rather than simple transaction counts.
- The extended TOR masks are dense semantic encodings. Multiple related aliases intentionally share masks, especially deprecated or renamed streaming-write forms that point to newer WCiL/WCiLF event names.

## Dependencies

- This file depends on the Linux perf PMU event JSON schema used under `tools/perf/pmu-events`. Required field interpretation is defined by perf's event-table tooling, not by this chunk.
- Consumers depend on the x86 uncore PMU support for Ice Lake Xeon and the CHA unit. The `Unit: "CHA"` string must match the unit naming expected by perf's generated tables and uncore driver/event resolver.
- `EventCode`, `UMask`, and `Counter` values depend on Intel's Ice Lake Xeon uncore performance-monitoring specification. The descriptions use Intel protocol terms such as CHA, HA, CMS, TOR, WBQ, snoop filter, AD/AK/AKC/BL/IV rings, IA, IO, DDR, PMM, RFO, DRd, CRd, ItoM, WCiL, and WCiLF.
- Event naming depends on neighboring objects in the same JSON array. Related families before and after this chunk complete partial sets, such as the earlier `WBQ1_REJECT` subevents before line 5372 and the remaining `TxR_HORZ_CYCLES_NE` subevents after line 10337.
- The generated event aliases and formatting used by `perf list` depend on external generation code. This chunk only provides source data; it does not show the generated C representation.

## Risks And Invariants

- JSON object integrity is a key invariant. This requested range starts and ends mid-object, so chunk-local validation will fail unless combined with adjacent chunks.
- Event names must remain stable and unique within the file. Perf users, scripts, and generated aliases rely on exact `EventName` strings.
- `EventCode`/`UMask` pairings are hardware contracts. A small typo in an extended TOR mask can silently measure a different request class.
- Counter restrictions matter. TOR occupancy entries use only counter `0`; broadening them to `0,1,2,3` would misrepresent hardware capabilities.
- `*_ALL` masks are expected to match documented combinations such as credited plus uncredited. Examples visible here include AD all as `0x11` and BL all as `0x44`.
- Some descriptions appear stale or copy-pasted. Examples include snoop response public descriptions that mention `RspI` generically while the subevent is a different response class, and some TOR streaming-write descriptions that say "Data read" while describing WCiL/WCiLF write traffic. Treat descriptions as helpful metadata, but treat encodings as the behaviorally critical fields.
- Several events are explicitly deprecated in `BriefDescription` and refer to newer names, while still carrying usable encodings. Removing them can break users that rely on older event names.
- Some objects omit `PublicDescription`, especially in `UNC_CHA_SNOOP_RSP_MISC.*` and deprecated TOR aliases. Consumers must tolerate optional description fields.
- The file contains non-ASCII replacement-like punctuation in some descriptions outside ordinary code semantics, such as question marks in possessives near snoop filter descriptions. Documentation cleanup should avoid changing event encodings.

## Unresolved Cross-Chunk References

- The full `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY` object begins before line 5372, so its complete record is resolved only by the previous chunk.
- The `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` object continues after line 10337, and the remaining horizontal not-empty subevents continue in the next chunk.
- The top-level JSON array opening, earlier cache/CHA event families, and final array closing are outside this requested span.
- The exact perf build-time transformation from this JSON to generated C tables is outside this file chunk.
- Hardware-level semantics for extended TOR `UMask` bitfields, opcode matching (`MATCH_OPC`, `PREMORPH_OPC`), and request-class abbreviations require Intel uncore documentation or other chunks/files; this chunk exposes the encodings but not the decoder.
