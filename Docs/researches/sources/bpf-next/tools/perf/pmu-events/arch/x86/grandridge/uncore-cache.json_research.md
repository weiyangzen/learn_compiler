# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-cache.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-cache.json`
- Purpose: Grand Ridge uncore cache/CHA event catalog for `perf`, covering `CHACMS` and `CHA` units with clock, distress/throttle, LLC lookup, victimization, request, queue, TOR insert, and TOR occupancy metrics.
- Important symbols/config: `EventName` is the exported perf alias; `Unit` distinguishes `CHACMS` vs `CHA`; `EventCode`+`UMask` encode the PMU selector; `Counter` constrains usable counters; `PerPkg: "1"` marks package-scoped events. Several lookup/TOR events use large composite `UMask` values and repeated “LOCAL/HIT/MISS” families.
- Dependencies/integration: Depends on perf’s JSON PMU parser understanding extra fields like `PortMask`, `Experimental`, and `PublicDescription`. Integrates as the Grand Ridge uncore cache taxonomy that users select by symbolic event name.
- Risks/study notes: This file is dense and filter-heavy. Some descriptions explicitly warn that the CHA LLC lookup equation is non-standard and requires specific state/filter bits or the event counts nothing. There is heavy near-duplication between `TOR_INSERTS` and `TOR_OCCUPANCY`, so review should verify name/code/mask symmetry and watch for copy/paste drift in long opcode matrices.
