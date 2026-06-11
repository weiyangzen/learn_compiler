# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json/chunk-15469d371663-00001-of-00002_research.md` |
| 2 | 262144-357694 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json/chunk-15469d371663-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-15469d371663-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`

Partial JSON event table for Linux `perf` PMU events on Intel Sapphire Rapids uncore cache/CHA units. Each array entry describes one named event or subevent with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, `PublicDescription`, and sometimes `Experimental` or `PortMask`.

Important configuration patterns:
- All visible events target `"Unit": "CHA"` and most are package-scoped via `"PerPkg": "1"`.
- Most counters use `"Counter": "0,1,2,3"`, but occupancy events such as `UNC_CHA_RxC_OCCUPANCY.*` are restricted to `"Counter": "0"`.
- Event families are encoded by shared `EventCode` plus varying `UMask`, for example:
  - `UNC_CHA_LLC_LOOKUP.*` uses `EventCode: 0x34`.
  - `UNC_CHA_TOR_INSERTS.*` uses `EventCode: 0x35`.
  - `UNC_CHA_LLC_VICTIMS.*` uses `EventCode: 0x37`.
  - `UNC_CHA_REQUESTS.*` uses `EventCode: 0x50`.
  - `UNC_CHA_SNOOPS_SENT.*` uses `EventCode: 0x51`.
  - `UNC_CHA_SNOOP_RESP*` uses `EventCode: 0x5c`/`0x5d`.
- Several `TOR_INSERTS` and `LLC_LOOKUP` masks are large extended masks, not simple 8-bit umasks. Some CXL-related entries also include `PortMask: "0x000"`.

Major visible event groups:
- CHA clocking and bypass: `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, `UNC_CHA_BYPASS_CHA_IMC.*`.
- Core snoop issuance and snoop responses: `UNC_CHA_CORE_SNP.*`, `UNC_CHA_SNOOPS_SENT.*`, `UNC_CHA_SNOOP_RESP.*`, `UNC_CHA_SNOOP_RESP_LOCAL.*`.
- Directory and HitMe cache behavior: `UNC_CHA_DIR_LOOKUP.*`, `UNC_CHA_DIR_UPDATE.*`, `UNC_CHA_HITME_*`.
- LLC lookup/victimization: `UNC_CHA_LLC_LOOKUP.*`, `UNC_CHA_LLC_VICTIMS.*`.
- Memory-controller traffic and backpressure: `UNC_CHA_IMC_READS_COUNT.*`, `UNC_CHA_IMC_WRITES_COUNT.*`, `UNC_CHA_READ_NO_CREDITS.MC0` through `MC5`.
- Request/ingress queues and rejects/retries: `UNC_CHA_REQUESTS.*`, `UNC_CHA_RxC_*`.
- TOR allocation filters for IA, IO, local/remote memory, DDR/PMM/CXL, hit/miss, opcode families, and address target classes.

Dependencies and integration role:
- This file is data consumed by `perf` PMU event tooling, likely generated into event tables or read by scripts under `tools/perf/pmu-events`.
- Correctness depends on consumers interpreting JSON string fields like `EventCode`, `UMask`, `Counter`, `PortMask`, and flags such as `Experimental` consistently.
- Event naming follows perf’s uncore convention: uppercase family name plus subevent after a dot, e.g. `UNC_CHA_TOR_INSERTS.IA_MISS_DRD_LOCAL`.

Risks:
- The provided chunk ends mid-entry at `"PublicDe`, so the chunk alone is not valid JSON. Do not validate this excerpt as a complete file.
- Some entries omit `UMask` despite descriptions saying filters or states must be selected, for example several `*_F` or abstract filter entries. Consumers must tolerate missing optional fields.
- Many descriptions are duplicated or slightly inconsistent with event names; study should prioritize `EventCode`/`UMask`/`EventName` for machine behavior and descriptions for human interpretation.
- Extended `UMask` values exceed byte-sized masks; tooling assuming 8-bit masks would misconfigure many `TOR_INSERTS` events.
- Numerous entries are marked `"Experimental": "1"`, indicating weaker stability or validation expectations.

Study notes:
- Treat each object as a PMU encoding record: `EventName` is the user-facing perf event, while `EventCode` plus `UMask`/optional masks define hardware selection.
- `UNC_CHA_LLC_LOOKUP.*` has special caveats in descriptions: many lookups require selecting cache/SF states, and requests may increment multiple times.
- `UNC_CHA_TOR_INSERTS.*` is the densest visible family and encodes traffic source, opcode, hit/miss, target locality, and memory technology in large masks.
- Queue reject/retry families are highly regular; compare `IRQ`, `PRQ`, `IPQ`, `RRQ`, `WBQ`, `ISMQ`, `REQ_Q`, and `OTHER` variants by shared subevent suffixes like `AD_REQ_VN0`, `LLC_OR_SF_WAY`, and `PA_MATCH`.

### Chunk 2: `chunk-15469d371663-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`

**Purpose:** Partial JSON event table for Linux `perf` PMU event metadata on Intel Sapphire Rapids uncore cache/CHA units. This chunk defines many CHA events, mainly TOR insert and TOR occupancy filters, plus write-credit, writeback-push, and XPT prefetch events.

**Important configuration/symbols:** Entries are JSON objects with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, and `PublicDescription`. Visible event families include `UNC_CHA_TOR_INSERTS.*` with `EventCode` `0x35`, `UNC_CHA_TOR_OCCUPANCY.*` with `EventCode` `0x36`, `UNC_CHA_WB_PUSH_MTOI.*` with `EventCode` `0x56`, `UNC_CHA_WRITE_NO_CREDITS.*` with `EventCode` `0x5a`, and `UNC_CHA_XPT_PREF.*` with `EventCode` `0x6f`. Most events target `Unit: "CHA"` and are per-package via `PerPkg: "1"`.

**Dependencies/integration role:** This file is data consumed by perf’s PMU event tooling, not executable logic. The event names and masks allow `perf` to expose human-readable aliases for Sapphire Rapids uncore CHA counters. Counter availability is encoded directly: TOR occupancy events mostly use counter `0`, while inserts and other count events commonly allow counters `0,1,2,3`.

**Notable event coverage:** TOR occupancy entries distinguish IA vs IO initiators, hits vs misses, local vs remote home/target memory, DDR vs PMM, CXL accelerator memory, opcode classes such as `DRD`, `RFO`, `CRD`, `ITOM`, `WCIL`, `WCILF`, and queue/source classes like `IRQ_IA`, `PRQ`, `RRQ`, `WBQ`, `IPQ`. Several CXL-specific events use large extended `UMask` values such as `0x10c0018201`.

**Risks/quirks:** The chunk begins mid-field (`scription`), so the first visible object is incomplete from this partial view. Several entries lack `UMask`, likely relying on extended qualifier behavior or definitions outside this visible chunk; this should not be interpreted without the full file or schema. Many events are marked `Experimental`, meaning downstream consumers should treat availability/semantics as less stable. Some descriptions appear duplicated, truncated, or inconsistent, for example repeated trailing `T`, `IO_RFO` brief text saying “ItoM,” and `IA_LLCPREFCODE` describing data read.

**Study notes:** The core modeling pattern is one hardware event code plus many semantic subevents encoded by `UMask`. For TOR occupancy, values represent cycle-accumulated occupancy, not simple transaction counts. For TOR inserts, values count successful TOR insertions. When studying or validating this file, check uniqueness of `EventName`, correctness of `UMask` width for extended masks, and consistency between brief/public descriptions and encoded filters.
