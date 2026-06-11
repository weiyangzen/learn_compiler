# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/frontend.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/frontend.json`
- Purpose: Silvermont front-end event set covering branch-address resteers, decode restrictions, I-cache behavior, and MSROM entry.
- Important symbols/configuration: `BACLEARS.*`, `DECODE_RESTRICTION.PREDECODE_WRONG`, `ICACHE.*`, and `MS_DECODED.MS_ENTRY` are the key symbols; all use counters `0,1` and sampling defaults.
- Dependencies: standard core PMU JSON fields only; semantic overlap exists with `other.json` (`FETCH_STALL`) and `pipeline.json` (`NO_ALLOC_CYCLES.NOT_DELIVERED`).
- Integration role: supplies fetch/decode-path observability needed to classify front-end bottlenecks on Silvermont.
- Risks: `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` is not here even though it is front-end related; it is placed in `cache.json`, so category boundaries are non-obvious. Public descriptions also include some duplicated or slightly malformed text.
- Study notes: `BACLEARS` is about front-end resteer corrections, not retired branch mispredictions; `MS_DECODED.MS_ENTRY` is a good proxy for microcoded instructions, assists, or faults reaching the MSROM path.
