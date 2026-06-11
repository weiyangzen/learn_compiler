# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/frontend.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/frontend.json`
- Purpose: frontend/branch-prediction/cache-fetch event definitions for Elkhart Lake.
- Important symbols/configuration: `BACLEARS.*` subdivides branch predictor corrections by branch type; `DECODE_RESTRICTION.PREDECODE_WRONG` tracks decode throttling from wrong length prediction; `ICACHE.*` covers accesses, hits, and misses.
- Dependencies/integration: complements topdown frontend-bound slots in `pipeline.json` and instruction-fetch memory stall events in `cache.json`.
- Risks: `ICACHE.*` descriptions emphasize cacheline/new-byte-chunk semantics rather than every fetch, so these counters are not raw instruction counts. `BACLEARS` variants are specific predictor-correction signals and should not be conflated with retired mispredicts.
- Study notes: this file captures “why fetch/decode underdelivered” at a lower level than the slot-based topdown events.
