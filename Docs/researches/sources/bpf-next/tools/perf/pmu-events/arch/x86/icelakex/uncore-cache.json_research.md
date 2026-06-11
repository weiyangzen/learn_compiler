# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json/chunk-1f293cd2d6cc-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json/chunk-1f293cd2d6cc-00002-of-00003_research.md` |
| 3 | 524288-619244 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json/chunk-1f293cd2d6cc-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1f293cd2d6cc-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`

This chunk is a JSON PMU event table for Ice Lake Xeon uncore cache/home-agent monitoring, specifically `Unit: "CHA"` events. Each object defines a perf-visible event such as `UNC_CHA_LLC_LOOKUP.DATA_READ`, with hardware encoding fields like `EventCode`, `UMask`, `Counter`, `PerPkg`, plus user-facing descriptions and flags such as `Experimental` and `Deprecated`.

Important schema fields visible here are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and sometimes `PublicDescription`. Most events target counters `0,1,2,3`, but occupancy events such as `UNC_CHA_RxC_OCCUPANCY.*` are restricted to counter `0`. `UNC_CHA_CLOCKTICKS` has no visible `EventCode`, suggesting it is handled specially or relies on implicit tooling behavior. Several filter-style events, such as some `*_F`, `*_ONLY`, and many `PIPE_REJECT.*` entries, lack visible `UMask`.

Major event families in this chunk include deprecated `UNC_CHA_2LM_*` aliases pointing to newer `UNC_CHA_PMM_*` names, CMS agent credit acquired/occupancy events, CHA-to-iMC bypass/read/write/credit events, directory lookup/update events, HitME cache lookup/hit/miss/update events, horizontal/vertical ring usage/bounce/starvation events, LLC lookup and victimization events, request classification events, and RxC queue insert/reject/retry/occupancy events. The `UNC_CHA_LLC_LOOKUP.*` family is especially important: its descriptions warn about non-standard filtering, repeated increments for repeated lookups, and the need to select cache/SF state bits in `UMask` for meaningful counts.

Dependencies are data-level rather than code-level: this file depends on perf’s PMU event JSON parser understanding Intel event-table conventions, including optional fields, hex string encodings, deprecated aliases, per-package uncore scope, and CHA unit naming. It also depends on downstream tooling preserving large `UMask` values such as `0x1fffff` and not assuming masks fit in 8 bits.

Integration role: this is architecture-specific event metadata under `tools/perf/pmu-events/arch/x86/icelakex`, used to expose named uncore cache/CHA events to perf users instead of requiring raw event encodings. The event names and descriptions are part of the user-facing ABI of perf event lookup, even though the file itself is data.

Risks and inconsistencies visible in the chunk: many entries are marked `Experimental`, so measurements may be unstable or poorly documented. Deprecated aliases must remain valid enough for compatibility while steering users to replacement names. Some entries appear copy-pasted or inconsistent, for example `UNC_CHA_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` have descriptions saying transgress 4/5 while their names encode 6/7. `UNC_CHA_READ_NO_CREDITS.MC8` through `MC13` have no visible `UMask`, unlike `MC0` through `MC7`. Several queue/reject events share generic descriptions and may require external register documentation to interpret correctly. The provided chunk ends mid-object, so file-level JSON validity and later events cannot be assessed from this view.

Study notes: treat this file as a declarative hardware-event catalog, not executable logic. When studying it, group entries by common `EventCode` and `EventName` prefix, then compare `UMask` values and description filters. Be careful with `UNC_CHA_LLC_LOOKUP.*`: the descriptions explicitly say some combinations count nothing unless state bits are selected. Also distinguish count events from occupancy/cycle events; the same counter set does not imply the same measurement semantics.

### Chunk 2: `chunk-1f293cd2d6cc-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`

Partial JSON data for Linux `perf` PMU event definitions targeting Ice Lake Xeon uncore cache/CHA units. The chunk contains event objects consumed as metadata, not executable logic. Each entry maps a symbolic perf event name to hardware selector fields such as `EventCode`, `UMask`, allowed `Counter`, `Unit`, and descriptive text.

Important fields and symbols:
- `EventName`: perf-facing symbolic names, mostly `UNC_CHA_*`, covering CHA queues, snoop traffic, TOR inserts/occupancy, and mesh transgress/egress behavior.
- `EventCode`: hardware event selector, repeatedly used across event families, e.g. `0x35` for `UNC_CHA_TOR_INSERTS.*`, `0x36` for `UNC_CHA_TOR_OCCUPANCY.*`, `0x5C/0x5D` for snoop responses, `0xE0`-`0xE5` for RxR ingress/bypass/starvation, and `0xA2`-`0xA7` for TxR horizontal egress metrics.
- `UMask`: subevent filter. Some are simple bit masks like `0x1`, `0x40`; TOR events use extended masks such as `0xc817fe01`.
- `Counter`: most insert/count events allow `0,1,2,3`; occupancy events shown use only `0`.
- `Unit`: consistently `CHA`, indicating Caching/Home Agent uncore PMU scope.
- `PerPkg`: consistently `1`, so events are package-scoped.
- `Experimental` and `Deprecated`: mark unstable or compatibility aliases. Examples include deprecated `UNC_CHA_TOR_INSERTS.DDR4`, `IA_HIT_LLCPREFCRD`, and several `*_DRAM` aliases pointing to newer `*_DDR` names.

Main event groups visible:
- WBQ reject reasons: `UNC_CHA_RxC_WBQ1_REJECT.*`.
- RxR ingress/transgress metrics: `UNC_CHA_RxR_INSERTS.*`, `OCCUPANCY.*`, `BYPASS.*`, `CRD_STARVED.*`, `BUSY_STARVED.*`.
- Snoop filter and snoop traffic: `UNC_CHA_SF_EVICTION.*`, `UNC_CHA_SNOOPS_SENT.*`, `UNC_CHA_SNOOP_RESP.*`, `UNC_CHA_SNOOP_RESP_LOCAL.*`, `UNC_CHA_SNOOP_RSP_MISC.*`.
- Transgress credit stalls: `UNC_CHA_STALL0_*` and `UNC_CHA_STALL1_*`, split by AD/BL agent, agent index, and transgress number.
- TOR inserts and occupancy: dense `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*` matrices by requester type (`IA`, `IO`), hit/miss, opcode-like request class (`DRD`, `RFO`, `ITOM`, `WCIL`, `WCILF`, etc.), memory target (`DDR`, `PMM`), and locality (`LOCAL`, `REMOTE`).
- TxR horizontal CMS metrics: `UNC_CHA_TxR_HORZ_ADS_USED.*`, `BYPASS.*`, `CYCLES_FULL.*`, `CYCLES_NE.*`.

Dependencies and integration role:
- The file depends on perf’s PMU events JSON schema and parser expectations: string-valued hex fields, known keys like `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, and `Deprecated`.
- It integrates into perf’s generated event tables for x86 Ice Lake Xeon, letting users select these uncore events by name instead of manually programming event code and umask values.
- Hardware semantics are encoded entirely in data; correctness depends on matching Intel uncore PMU definitions.

Risks:
- The chunk begins and ends inside JSON objects, so validity of the full file cannot be determined from this excerpt alone.
- Several descriptions appear copy/paste-heavy or inconsistent, e.g. some “remote” prefetch descriptions still say “local IA,” and one `IA_HIT_SPECITOM` brief says hit while public text says missed.
- Some entries omit `UMask`, likely relying on default qualification behavior; consumers must handle absent masks.
- Deprecated aliases intentionally duplicate masks, which can confuse event discovery unless tooling surfaces `Deprecated`.
- Extended `UMask` values are large and hardware-specific; transcription errors would silently misprogram counters.

Study notes:
- Treat `EventCode` plus `UMask` as the ABI-relevant payload.
- Compare `TOR_INSERTS` vs `TOR_OCCUPANCY`: inserts count successful allocations, while occupancy accumulates valid entries per cycle and is restricted to counter `0` in this chunk.
- Watch naming conventions: suffixes encode source, hit/miss, request opcode, memory type, and local/remote home target.
- `Experimental: "1"` is common here; scripts or documentation may need to distinguish stable events from exploratory ones.

### Chunk 3: `chunk-1f293cd2d6cc-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`

This chunk is the tail of a perf PMU events JSON table for Intel Ice Lake Xeon uncore cache/CHA events. It defines event records consumed by perf’s PMU event tooling, with each object mapping a public event name to hardware encoding fields such as `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and descriptive text.

Important symbols are the `EventName` strings, all in the `UNC_CHA_*` namespace. The visible chunk covers CHA Common Mesh Stop traffic and ring activity: horizontal transgress/egrress queue cycles, inserts, NACKs, occupancy, and starvation; vertical egress bypass, ADS use, full/not-empty cycles, inserts, NACKs, occupancy, and starvation; vertical ring in-use counters for AD/AK/AKC/BL/IV/TGC rings; writeback push-to-LLC/memory events; iMC write-credit-empty filters; and XPT prefetch sent/drop counters. Most records are marked `"Experimental": "1"`, `"PerPkg": "1"`, `"Unit": "CHA"`, and support counters `"0,1,2,3"`.

The data is declarative rather than executable. Its integration role is to let perf expose human-readable event aliases and descriptions for Ice Lake Xeon CHA uncore counters, translating names like `UNC_CHA_TxR_VERT_OCCUPANCY0.AD_AG0` into event code/umask pairs such as `0x90/0x1`.

Dependencies are schema-level: perf’s pmu-events generator/parser must accept this JSON shape and fields. Hardware dependency is the Ice Lake Xeon CHA PMU encoding. No code-level imports are visible in this chunk.

Risks and data-quality notes: several descriptions appear inconsistent or copy-pasted. `*_CYCLES_FULL*` descriptions say “Queue Is Full” but public text says “was Not Full.” Some `AKC_AG*` vertical events describe AD or AK ring transactions. `UNC_CHA_TxR_VERT_STARVED1.TGC` has a brief/public description saying `AKC - Agent 0`. `UNC_CHA_WRITE_NO_CREDITS.MC8` through `MC13` omit `UMask`, unlike `MC0` through `MC7`, which may be intentional if encoded elsewhere but is not evident in the chunk. Ring descriptions contain stale platform wording such as “JKT” and malformed phrases like “We really have two rings in --”.

Study notes: treat `EventCode` plus `UMask` as the ABI-relevant hardware selector. The suffixes encode filters: ring type (`AD`, `AK`, `AKC`, `BL`, `IV`, `TGC`), direction/parity (`UP_EVEN`, `DN_ODD`), credit class (`CRD`, `UNCRD`, `ALL`), agent (`AG0`, `AG1`), or memory controller (`MC0` etc.). Because this is a partial chunk, do not assume file-level completeness or uniqueness beyond the visible records.
