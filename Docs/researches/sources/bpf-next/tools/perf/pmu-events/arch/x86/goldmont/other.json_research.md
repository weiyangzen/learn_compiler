# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/other.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/other.json`
- Purpose: miscellaneous Goldmont PMU aliases for fetch-stall aggregates and hardware interrupt state/receipt.
- Important symbols/configuration: `FETCH_STALL.ALL` and `FETCH_STALL.ITLB_FILL_PENDING_CYCLES` both use `EventCode 0x86`; `HW_INTERRUPTS.{RECEIVED,MASKED,PENDING_AND_MASKED}` share `0xCB` with different `UMask`s.
- Dependencies: standard core PMU JSON schema only.
- Integration role: catches residual front-end stall time not explained by the more specific frontend file and exposes interrupt masking/arrival behavior that can affect latency investigations.
- Risks: `FETCH_STALL.ALL` is broad and overlaps specific causes from both `frontend.json` and `cache.json`; it is a symptom counter, not a root-cause counter. Interrupt masking counters are cycle-based state counters, whereas `RECEIVED` is an event count.
- Study notes: treat this as the “glue” file. It is most useful when correlated with more specific frontend/cache/TLB events rather than used alone.
