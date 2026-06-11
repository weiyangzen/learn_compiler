# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json/chunk-07ee1eb7a2b5-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json/chunk-07ee1eb7a2b5-00002-of-00003_research.md` |
| 3 | 524288-525371 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json/chunk-07ee1eb7a2b5-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-07ee1eb7a2b5-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`

**Purpose:** JSON PMU event table for Intel Skylake-X uncore cache/home agent (`CHA`) events consumed by Linux `perf` PMU tooling. The chunk is data-only: it maps event names to low-level encodings such as `EventCode`, `UMask`, `Counter`, optional `Filter`, and metadata.

**Important symbols/configuration:** Events are named under `UNC_CHA_*`, with families for CMS/transgress credits, CHA/iMC bypass and reads/writes, core snoops, directory lookup/update, HitMe cache, LLC lookups/victims, snoop filter evictions, snoop responses, ingress/retry queues, TOR inserts/occupancy, and horizontal/vertical mesh ring egress. Common fields are `Unit: "CHA"`, `PerPkg: "1"`, `Counter: "0,1,2,3"` or occupancy-only `Counter: "0"`, plus `Experimental` and `Deprecated` flags. Some events require explicit filters like `Filter: "config1=0x40233"` for TOR opcode-qualified variants.

**Dependencies:** Depends on the `perf` pmu-events JSON format and the Skylake-X uncore CHA PMU encoding model. Hardware interpretation depends on CHA event select/umask bits, counter availability, and `config1` filter programming exposed by perf.

**Integration role:** This file supplies user-facing event aliases for `perf list`, `perf stat`, and related generated PMU tables. It bridges readable names such as `UNC_CHA_TOR_INSERTS.IA_MISS_DRD` to register-level event encodings.

**Risks:** Many entries are marked `Experimental`, so semantics may be unstable or vendor-qualified. Several entries are `Deprecated` and point to replacements. Occupancy events are often restricted to counter `0`, so scheduling them with other counter-0-only events can fail. Some descriptions are visibly truncated in this chunk, and naming is inconsistent in places, e.g. `CRD` vs `CREDITS`, `RSP_WBWB`, and duplicated/odd descriptions. `UNC_CHA_LLC_LOOKUP.*` notes non-standard filtering and says state bits must be selected, so naive use can count nothing.

**Study notes:** Treat each event as `(EventCode, UMask, optional Filter)` rather than as executable logic. Pay close attention to event families: inserts count allocations, occupancy accumulates valid entries per cycle, retries/rejects diagnose queue pressure, and ring/TxR/RxR events expose mesh congestion. The provided chunk is partial and ends mid-entry, so file-level validity cannot be confirmed from this view alone.

### Chunk 2: `chunk-07ee1eb7a2b5-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`

This chunk is a partial JSON event table for Intel Skylake-X uncore cache/CHA performance monitoring events used by `perf` PMU event tooling. Each visible object describes one named hardware event or alias with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `Deprecated`, and human-readable descriptions.

Important visible event families include:

- `UNC_CHA_TxR_VERT_*`: vertical Common Mesh Stop egress events for insertions, occupancy, cycles-not-empty, NACKs, and starvation, split by ring/message class such as `AD`, `AK`, `BL`, `IV` and agent selectors like `AG0`/`AG1`.
- `UNC_CHA_UPI_CREDITS_ACQUIRED.*` and `UNC_CHA_UPI_CREDIT_OCCUPANCY.*`: UPI ingress credit allocation and occupancy events. Descriptions note that link selection is external to the event and only one UPI link can be monitored at a time.
- `UNC_CHA_VERT_RING_*_IN_USE.*`: vertical ring utilization events for `AD`, `AK`, `BL`, and `IV`, with directional/even/odd masks.
- `UNC_CHA_WB_PUSH_MTOI.*`, `UNC_CHA_WRITE_NO_CREDITS.*`, and `UNC_CHA_XSNP_RESP.*`: writeback handling, memory-controller credit stalls, and cross-snoop response classification.
- Many deprecated legacy aliases beginning with `UNC_C_` or `UNC_H_`, each pointing in `BriefDescription` to the newer `UNC_CHA_*` name while preserving older event encodings.

The key configuration contract is the mapping from symbolic `EventName` to hardware selector values. `EventCode` and `UMask` are hex strings consumed by perf’s PMU event parser. `Counter` constrains usable counters; most events allow `0,1,2,3`, while some occupancy-style events are limited to counter `0`. `Unit: "CHA"` marks all visible events as CHA uncore events, and `PerPkg: "1"` indicates package-scoped counting.

Dependencies are data-format rather than code-level: this file depends on perf’s pmu-events JSON schema and generation/parsing pipeline accepting these field names and string values. The visible chunk has no imports or executable logic.

Integration role: this file supplies Skylake-X event metadata so users can select named uncore cache events through `perf` instead of manually specifying raw event codes and masks. Deprecated entries provide backward compatibility for older event names while guiding users to newer `UNC_CHA_*` names.

Risks and caveats:

- This is a partial chunk: it begins and ends mid-file, so full JSON validity and complete event coverage cannot be confirmed here.
- Many entries are marked `Experimental`, so measurements may be less stable or less documented.
- Deprecated aliases remain present and may duplicate newer events; consumers should prefer the referenced `UNC_CHA_*` names.
- Some descriptions contain apparent wording issues or inconsistencies, such as “credits available” while describing “credits in use cycles,” and `IV_AG0`/`IV_AG1` naming in deprecated aliases despite newer `IV` names.
- UPI credit events require external link-selection setup; the event definition alone is not enough to monitor all links.

Study notes: treat this file as an ABI-like data table for hardware PMU programming. The important things to compare across entries are `EventCode`, `UMask`, counter constraints, and deprecation mapping, not the prose alone. For derived metrics such as average credit lifetime, the descriptions explicitly suggest pairing credit acquisition events with occupancy events.

### Chunk 3: `chunk-07ee1eb7a2b5-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`

This chunk is the end of a perf PMU event-definition JSON file for Skylake-X uncore cache/CHA events. It contains three event records and closes the top-level JSON array.

Important visible symbols/configuration:

- `EventName` values:
  - `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`
  - `UNC_H_XSNP_RESP.EXT_RSPS_FWDM`
  - `UNC_H_XSNP_RESP.EXT_RSP_HITFSE`
- All three are marked:
  - `"Deprecated": "1"`
  - `"Experimental": "1"`
  - `"PerPkg": "1"`
  - `"Unit": "CHA"`
  - `"Counter": "0,1,2,3"`
  - `"EventCode": "0x32"`
- `UMask` differentiates the events:
  - `0x22`
  - `0x28`
  - `0x21`

Dependencies/integration role:

These entries are data consumed by perf’s PMU event tooling, not executable code. The schema-like fields map architectural event names to uncore CHA counter encodings. The `BriefDescription` fields direct users/tools toward replacement events named under `UNC_CHA_XSNP_RESP.*`.

Risks/study notes:

- These are deprecated aliases using the older `UNC_H_XSNP_RESP.*` naming form. Consumers should prefer the replacement `UNC_CHA_XSNP_RESP.*` events referenced in `BriefDescription`.
- Because the file is JSON data, correctness depends on preserving valid array/object syntax; this chunk includes the final closing `]`.
- The common `EventCode` with differing `UMask` values suggests related response subevents encoded under the same event selector.
