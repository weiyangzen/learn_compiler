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
