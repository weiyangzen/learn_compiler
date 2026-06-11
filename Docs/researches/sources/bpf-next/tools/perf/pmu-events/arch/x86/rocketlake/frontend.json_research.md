# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/frontend.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/frontend.json`
- Purpose: Rocket Lake front-end PMU catalog covering branch-address clears, decode/uop-delivery paths, I-cache stalls, DSB/MITE/MS transitions, and precise retired-frontend-latency events.
- Important fields: standard PMU metadata plus heavy use of `MSRIndex`/`MSRValue` for `FRONTEND_RETIRED.*` precise events. `CounterMask`, `EdgeDetect`, and `Invert` are used for cycle-threshold and “FE was OK” style encodings.
- Notable symbol groups: `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, `IDQ_UOPS_NOT_DELIVERED.*`.
- Dependencies/configuration: `FRONTEND_RETIRED.LATENCY_GE_*` entries are parameterized by MSR values that encode latency thresholds; `FRONTEND_RETIRED.*MISS` entries also depend on MSR setup, so their precision is not visible from `EventCode` alone.
- Integration role: this file supplies the front-end diagnosis vocabulary for Rocket Lake, especially for fetch latency vs bandwidth issues and DSB/MITE/MS path behavior.
- Risks: several events are explicit aliases (`DECODE.LCP`, `ICACHE_DATA.STALLS`, `ICACHE_TAG.STALLS`), so duplicate reporting is possible if tooling treats aliases as independent metrics; `FRONTEND_RETIRED` thresholds are easy to misuse because names differ only by suffix while MSR values carry the real selector logic.
- Study notes: read in two halves: delivery-path telemetry (`IDQ.*`, `DSB2MITE_*`, `BACLEARS`, `ICACHE_*`) and sampled retired blame events (`FRONTEND_RETIRED.*`). The latter are better for attribution; the former are better for aggregate throughput diagnosis.
