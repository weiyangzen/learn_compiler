# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/frontend.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/frontend.json`
- Purpose: catalogs front-end fetch/decode/uop-delivery events, plus PEBS-based retired front-end latency/miss events.
- Important symbols/configuration: major families are `BACLEARS`, `DECODE/ILD_STALL`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `ICACHE_TAG.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. `FRONTEND_RETIRED.*` entries are notable for `MSRIndex 0x3F7`/`MSRValue` filters and PEBS use.
- Dependencies: depends on generic counters and on FE-specific MSR filtering for `FRONTEND_RETIRED.*`. Many events are aliases sharing identical encodings, such as `DECODE.LCP` and `ILD_STALL.LCP`, or `ICACHE_64B.IFTAG_STALL` and `ICACHE_TAG.STALLS`.
- Integration role: this file supplies the low-level event basis for front-end bandwidth vs latency analysis: DSB vs MITE sourcing, icache/ITLB misses, DSB miss penalties, and underdelivery into the RAT. It clearly aligns with top-down groups like `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, and `IcMiss`.
- Risks: aliasing can cause duplicate-looking metrics if consumers do not deduplicate by encoding. `IDQ` events mix cycle counts, delivered-uop counts, thresholded cycle counts, and microcode interactions, so names alone are not enough to interpret them.
- Study notes: read in stages: fetch steering (`BACLEARS`, `ICACHE_*`), source selection (`DSB2MITE_SWITCHES`, `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`), then retirement-attributed stall attribution (`FRONTEND_RETIRED.LATENCY_GE_*` and miss filters).
