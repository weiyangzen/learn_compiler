# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json/chunk-b6f6e8e14e11-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json/chunk-b6f6e8e14e11-00002-of-00003_research.md` |
| 3 | 524288-531761 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json/chunk-b6f6e8e14e11-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b6f6e8e14e11-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`

Partial JSON PMU event table for Cascade Lake X uncore cache/CHA performance events, consumed by `perf` PMU event tooling. The file is a top-level JSON array of event objects; this chunk covers the beginning through part of the `UNC_CHA_TxR_VERT_CYCLES_FULL.*` family and is not a complete file view.

Purpose: maps human-readable perf event names to hardware programming fields for Cascade Lake X CHA/cache uncore counters. Most entries describe `Unit: "CHA"` events, generally package-scoped via `PerPkg: "1"`, with counter eligibility, event select codes, umasks, optional `Filter` encodings, and descriptions.

Important fields and symbols:
- `EventName`: public perf event identifier, e.g. `UNC_CHA_TOR_INSERTS.IA_MISS`, `UNC_CHA_LLC_LOOKUP.DATA_READ`, `UNC_CHA_SNOOP_RESP.RSPI`.
- `EventCode` and `UMask`: core hardware selector fields for each CHA event.
- `Counter`: allowed counter list. Most events use `0,1,2,3`; occupancy-style events often restrict to `0`.
- `Filter`: extra perf config encoding, commonly `config1=...`, used for opcode or transaction qualifiers such as RFO, DRD, CRD, MMIO, streaming stores, and IO request forms.
- `Experimental: "1"` marks many events as less stable or vendor-specialized.
- `Deprecated: "1"` marks superseded event aliases, especially older `LLC_VICTIMS.*`, `TOR_INSERTS.*`, and `TOR_OCCUPANCY.*` variants.
- `ScaleUnit: "64Bytes"` appears for streaming-store LLC reference events.

Major visible event families:
- Derived top-level aliases for LLC misses/references: `LLC_MISSES.MMIO_READ`, `LLC_MISSES.MMIO_WRITE`, `LLC_MISSES.UNCACHEABLE`, `LLC_REFERENCES.STREAMING_FULL/PARTIAL`.
- CHA credit and occupancy tracking for CMS agents: `UNC_CHA_AG{0,1}_{AD,BL}_CRD_{ACQUIRED,OCCUPANCY}.TGR*`.
- Mesh/ring and egress diagnostics: bypass, ring in-use, ring bounce, sink starvation, transgress ingress/egress occupancy, inserts, NACKs, ADS, bypass, and starvation.
- LLC/cache behavior: `UNC_CHA_LLC_LOOKUP.*`, `UNC_CHA_LLC_VICTIMS.*`, `UNC_CHA_SF_EVICTION.*`, `UNC_CHA_MISC.*`.
- Directory and HitMe cache tracking: `UNC_CHA_DIR_LOOKUP.*`, `UNC_CHA_DIR_UPDATE.*`, `UNC_CHA_HITME_*`.
- iMC interaction: read/write counts, read-no-credit events, CHA-to-iMC bypass events.
- Request/snoop traffic: `UNC_CHA_REQUESTS.*`, `UNC_CHA_SNOOPS_SENT.*`, `UNC_CHA_SNOOP_RESP*`.
- Queue retry/reject/occupancy families: `UNC_CHA_RxC_*` for IRQ/IPQ/PRQ/RRQ/WBQ/ISMQ/request queues.
- TOR tracking: `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*`, with many local iA/IO, hit/miss, opcode-filtered, and deprecated aliases.

Dependencies and integration role: this data depends on perf’s PMU event JSON schema and the x86 uncore CHA PMU driver understanding fields such as `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and `Filter config1`. The file itself contains no executable logic; its role is ABI/tooling-facing metadata that lets `perf list`, `perf stat`, and related generated event tables expose model-specific named events.

Risks:
- Several `PublicDescription` values are visibly truncated in this chunk, especially some `TOR_INSERTS.MISS` and `TOR_OCCUPANCY.*` descriptions; verify against the full file before editing.
- Repeated pattern data is easy to corrupt mechanically: adjacent events often differ only by one bit in `UMask`, one suffix, or one `EventCode`.
- Deprecated aliases must remain consistent if tooling or users still reference them.
- Occupancy events restricted to `Counter: "0"` should not be broadened without hardware documentation.
- `Filter` encodings are opaque ABI-like constants; changing them can silently misprogram counters.

Study notes: treat this as a hardware event catalog, not application code. When reviewing, group by `EventCode` and suffix families, then check that suffix semantics match `UMask` bit patterns and descriptions. Pay special attention to `Experimental`, `Deprecated`, `Counter`, and `Filter` because those fields directly affect what perf exposes and how the kernel programs the PMU.

### Chunk 2: `chunk-b6f6e8e14e11-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`

This chunk is a partial JSON event table for Linux `perf` PMU events on Intel Cascade Lake X uncore CHA/cache hardware. It defines event metadata consumed by perf’s PMU event tooling: event names, event codes, unit masks, usable counters, package scope, experimental/deprecated flags, and user-facing descriptions.

Important visible schema fields are `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `BriefDescription`, `PublicDescription`, `PerPkg`, `Experimental`, and `Deprecated`. All visible non-deprecated active events use `Unit: "CHA"` and mostly `PerPkg: "1"`, meaning package-scoped CHA uncore events. `Counter` is usually `"0,1,2,3"`, but occupancy-style events such as `UNC_CHA_UPI_CREDIT_OCCUPANCY.*` and deprecated `UNC_C_TOR_OCCUPANCY.*` are restricted to counter `"0"`.

The active event families visible here cover several CHA subsystems:

- `UNC_CHA_TxR_VERT_*`: vertical ring egress occupancy, inserts, full/not-empty cycles, NACKs, and starvation. Variants encode ring class and agent, such as `AD_AG0`, `AK_AG1`, `BL_AG0`, and `IV`, with repeated `UMask` conventions like `0x1`, `0x10`, `0x2`, `0x20`, `0x4`, `0x40`, `0x8`.
- `UNC_CHA_UPI_CREDITS_ACQUIRED.*` and `UNC_CHA_UPI_CREDIT_OCCUPANCY.*`: UPI ingress credit acquisition and credit occupancy. Descriptions state these require selecting a UPI link through a link-select register and can monitor only one link at a time.
- `UNC_CHA_VERT_RING_*_IN_USE.*`: vertical AD/AK/BL/IV ring utilization, split by direction and even/odd where applicable.
- `UNC_CHA_WB_PUSH_MTOI.*`: writeback push handling to LLC versus memory.
- `UNC_CHA_WRITE_NO_CREDITS.*`: write credit exhaustion toward memory controllers `MC0_SMI0`, `MC1_SMI1`, and `EDC*_SMI*`.
- `UNC_CHA_XSNP_RESP.*`: core cross-snoop response classification, filtered by requester source (`ANY`, `CORE`, `EVICT`, `EXT`) and response state/forwarding pattern.

The latter half is dominated by compatibility aliases marked `"Deprecated": "1"`. These preserve older `UNC_C_*` and `UNC_H_*` event names while pointing users to newer `UNC_CHA_*` names in `BriefDescription`. Many deprecated aliases retain the same `EventCode`/`UMask` as their replacement, making them ABI/tooling-relevant for scripts or dashboards that still use legacy event names.

Dependencies are data-driven rather than code imports: correctness depends on perf’s JSON PMU event parser accepting these keys and on the kernel/perf PMU backend understanding the listed `Unit`, `EventCode`, and `UMask` encodings for Cascade Lake X CHA counters.

Risks and study notes:

- The provided chunk begins and ends mid-file, so JSON validity cannot be assessed from this chunk alone.
- Many descriptions contain wording inconsistencies, e.g. “Queue Is Full” entries whose public text says “Not Full,” and UPI occupancy descriptions saying credits “available” while brief text says “In Use Cycles.”
- Some active entries omit `Experimental` where nearby similar entries include it, such as `UNC_CHA_UPI_CREDIT_OCCUPANCY.VN0_BL_NCS`.
- Deprecated aliases are numerous and easy to confuse with active events; consumers should prefer `UNC_CHA_*` names unless intentionally testing backward compatibility.
- For analysis use, pair acquisition events with corresponding occupancy events when descriptions recommend average lifetime calculations, and respect counter restrictions such as occupancy events limited to counter `0`.

### Chunk 3: `chunk-b6f6e8e14e11-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`

This chunk is the tail of a perf PMU event JSON table for Intel Cascade Lake X uncore cache/CHA events. The visible entries are event descriptors consumed as data, not executable code. They define deprecated aliases for hardware performance monitoring events, mostly mapping older `UNC_H_*` names to newer `UNC_CHA_*` event names.

Important configuration fields are consistent across entries: `EventCode`, `UMask`, `EventName`, `Unit`, `Counter`, `PerPkg`, `Deprecated`, and `Experimental`. Most entries use `EventCode: "0x32"` and `Unit: "CHA"` for cross-snoop response events. Counters are `"0,1,2,3"`, indicating valid CHA counter slots. `PerPkg: "1"` marks package-scoped counting. `Deprecated: "1"` and `Experimental: "1"` are metadata flags likely used by perf tooling when presenting or filtering events.

The visible event family is `UNC_H_XSNP_RESP.*`, with variants for source/category prefixes such as `ANY`, `CORE`, `EVICT`, and `EXT`, and response suffixes such as `RSPI_FWDFE`, `RSPI_FWDM`, `RSPS_FWDFE`, `RSPS_FWDM`, and `RSP_HITFSE`. Each `BriefDescription` explicitly redirects users to the replacement `UNC_CHA_XSNP_RESP.*` event. One preceding visible entry, `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`, uses `EventCode: "0x5A"` and `UMask: "0x2"`.

Dependencies are schema/tooling based: this file depends on perf’s PMU event JSON parser accepting these string-valued fields and interpreting Intel uncore event encodings. The integration role is to expose legacy Cascade Lake X uncore event names through `perf`, while steering users toward newer canonical CHA names.

Risks are mostly data-quality risks. Because these are deprecated aliases, incorrect `UMask` values or replacement names would silently mislead performance analysis. The repeated structure also creates copy/paste risk across closely related variants. Since the chunk ends with `]`, this appears to close the JSON array, but the full file start and surrounding schema context are not visible here.

Study notes: treat this as ABI-like tooling data. Event names are user-facing, so even deprecated names may need to remain stable for scripts. The `BriefDescription` replacement mapping is the key semantic content in this chunk; the numeric `EventCode`/`UMask` pairs are the key hardware-facing content.
