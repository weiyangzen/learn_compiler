# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json/chunk-6085a7308b44-00001-of-00002_research.md` |
| 2 | 262144-443965 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json/chunk-6085a7308b44-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6085a7308b44-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`

This chunk is the start of a perf PMU events JSON table for Snow Ridge X86 uncore cache/CHA events. It defines user-facing `perf` event aliases for CHA counters, mapping names like `UNC_CHA_LLC_LOOKUP.DATA_READ` or `UNC_CHA_TOR_INSERTS.IA_MISS` to hardware event selectors.

Important fields visible per event:
- `EventName`: perf alias, usually grouped as `UNC_CHA_<block>.<subevent>`.
- `EventCode`: hardware event select value, e.g. `0x34` for many LLC lookup filters, `0x35` for TOR inserts, `0x50` for CHA requests.
- `UMask`: unit mask/filter bits; some entries intentionally omit it.
- `Counter`: allowed counter indexes, commonly `0,1,2,3`; occupancy-specific `UNC_CHA_RxC_OCCUPANCY.IRQ` is limited to `0`.
- `Unit`: consistently `CHA`, integrating these definitions with the uncore CHA PMU.
- `PerPkg`: package-scoped counting marker, usually `"1"`.
- `Experimental` and `Deprecated`: metadata controlling maturity/visibility expectations.
- `BriefDescription` and `PublicDescription`: displayed documentation for perf users.

Major event families in this visible chunk include CMS agent credit acquisition/occupancy, ring bypass/use/bounce/starvation, ingress/retry/reject queue diagnostics, LLC lookup and victim events, snoop filter eviction, snoop send/response events, iMC read/write/credit events, pipe reject events, transgress ingress/credit/starvation events, and TOR insert filters.

The integration role is data-driven: perf’s PMU event tooling can consume this JSON to generate or expose named events for `perf list`, `perf stat`, and related tooling on matching Snow Ridge platforms. No executable logic is present here; correctness depends on schema compatibility and precise event/umask metadata.

Risks and oddities visible:
- The prompt is a partial chunk and ends mid-entry at `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF`, so full-file validity cannot be assessed from this view.
- Some entries omit `UMask` despite sharing an `EventCode`; consumers must tolerate events whose filtering is implicit or supplied elsewhere.
- Several descriptions contain likely text-quality artifacts, such as `cores? cache.?`.
- `UNC_CHA_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` have descriptions saying “Transgress 4” and “Transgress 5”, which conflicts with their event names.
- Deprecated aliases remain present, e.g. `UNC_CHA_LLC_LOOKUP.CODE`, `DATA_RD`, `DATA_READ_ALL`, `DMND_READ_LOCAL`, `WRITE_LOCAL`, and `UNC_CHA_TOR_INSERTS.DDR4`.
- LLC lookup events repeatedly warn that a state selection is required in `UMask`; incorrect combinations can count nothing.
- Some events use broad composite masks, e.g. `0x1fffff`, `0xc001ffff`, making bit-level interpretation important for study.

Study notes: treat this file as authoritative event metadata, not behavior. The useful reading pattern is to group entries by shared `EventCode` and prefix, then compare `UMask` values to understand filter composition. Pay special attention to `Experimental` and `Deprecated` when choosing stable perf event names.

### Chunk 2: `chunk-6085a7308b44-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`

Partial JSON view of Intel Snow Ridge X uncore CHA PMU event definitions consumed by `perf` PMU event tooling. The visible entries are data records, not executable code, describing event aliases, event selectors, umasks, counter constraints, package scope, and user-facing descriptions.

Important schema fields visible:

- `EventName`: perf-visible symbolic event name, mostly `UNC_CHA_*`.
- `EventCode`: raw hardware event selector, including `0x35`, `0x36`, `0x90`-`0xA7`, `0xB0`-`0xB5`, `0x56`, `0x5A`, `0x6f`.
- `UMask`: subevent/filter mask when supplied. Some events intentionally omit it in this chunk.
- `Counter`: allowed CHA counter indexes. TOR occupancy uses only `"0"`; many others allow `"0,1,2,3"`.
- `Unit`: consistently `"CHA"` in the visible chunk.
- `PerPkg`: package-scoped events, consistently `"1"` where present.
- `Experimental`: marks many aliases as experimental.
- `BriefDescription` / `PublicDescription`: perf help text and semantic documentation.

The chunk mainly covers these event families:

- `UNC_CHA_TOR_INSERTS.*`: TOR insert counts for IA, IO, hit/miss, opcode, local target, interrupt, PRQ, and memory-category filters.
- `UNC_CHA_TOR_OCCUPANCY.*`: per-cycle TOR occupancy accumulation with similar filter taxonomy. These are restricted to counter `0`.
- `UNC_CHA_TxR_HORZ_*`: Common Mesh Stop horizontal egress occupancy, inserts, queue fullness/not-empty cycles, NACKs, bypass, ADS use, and starvation, split by AD/AK/AKC/BL/IV and credited/uncredited masks.
- `UNC_CHA_TxR_VERT_*`: vertical egress metrics split by agent/ring and sometimes spread across paired event codes ending in `0`/`1`.
- `UNC_CHA_VERT_RING_*_IN_USE.*`: vertical ring usage counters for AD, AK, BL, IV, AKC, and TGC directions/parity.
- `UNC_CHA_WB_PUSH_MTOI.*`, `UNC_CHA_WRITE_NO_CREDITS.*`, and `UNC_CHA_XPT_PREF.*`: writeback push routing, iMC write credit exhaustion, and XPT prefetch sent/drop reasons.

Dependencies are implicit: this file depends on perf’s PMU events JSON parser accepting this schema and on Snow Ridge X CHA uncore PMU hardware interpreting the listed `EventCode`/`UMask` values. Integration role is declarative: these records become named perf events for users and tooling, mapping human-readable aliases to raw uncore encodings.

Risks and notable data-quality issues visible:

- The chunk begins mid-object, so full-file validity cannot be confirmed from this excerpt alone.
- Several entries omit `UMask`, including generic filters such as `ISOC`, `LOCAL_TGT`, `MISS`, `MMCFG`, `NEARMEM`, and write-credit `MC8`-`MC13`; this may be intentional but is important for consumers to handle.
- Some descriptions appear inconsistent or copy-pasted: vertical “Queue Is Full” descriptions say “was Not Full”; several `AKC` public descriptions reference AD/AK rings; horizontal starvation `AD_ALL` and `AD_UNCRD` share `UMask: 0x1`, as do `BL_ALL` and `BL_UNCRD`.
- Duplicate or overlapping encodings exist by design or error, e.g. `IA_MISS_FULL_STREAMING_WR` and `IA_MISS_WCILF` both use `0xc867fe01`; `IA_MISS_PARTIAL_STREAMING_WR` and `IA_MISS_WCIL` both use `0xc86ffe01`.
- `Experimental: "1"` is a string, not a JSON boolean, matching perf event-map conventions but worth preserving exactly.

Study notes: treat this as ABI-adjacent hardware metadata. Small textual changes affect discoverability; encoding changes affect measured hardware behavior. When editing, preserve JSON object shape, string-valued numeric fields, exact alias naming conventions, and counter restrictions.
