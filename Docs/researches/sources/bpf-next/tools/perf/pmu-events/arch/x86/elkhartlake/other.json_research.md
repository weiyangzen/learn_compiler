# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/other.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/other.json`
- Purpose: miscellaneous Elkhart Lake events that do not fit cleanly into cache/frontend/pipeline buckets, including bus locks, interrupt behavior, and generic offcore request classes.
- Important symbols/configuration: `BUS_LOCK.*`, `HW_INTERRUPTS.*`, and `OCR.*` entries for any-response/outstanding categories such as `OCR.ALL_CODE_RD.ANY_RESPONSE`, `OCR.PREFETCHES.ANY_RESPONSE`, and `OCR.UC_RD.OUTSTANDING`. Several names are explicit deprecations.
- Dependencies/integration: links older names to replacements (`BUS_LOCK.ALL` to `BUS_LOCK.SELF_LOCKS`, `C0_STALLS.*` to `MEM_BOUND_STALLS.*`) and provides broad request classes that complement the more specific cache/memory OCR definitions.
- Risks: deprecated compatibility names increase ambiguity in downstream tooling or documentation. Some events rely on `EdgeDetect` or `CounterMask`, so they are not interchangeable with simple accumulating counters.
- Study notes: this file is effectively a compatibility and catch-all layer; it is valuable for studying naming evolution in the PMU catalog.
