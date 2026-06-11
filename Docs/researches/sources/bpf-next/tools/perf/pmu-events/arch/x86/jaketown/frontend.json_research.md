# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/frontend.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/frontend.json`
- Purpose: enumerates Jaketown frontend/decode/fetch events: branch resteers, DSB/MITE behavior, i-cache misses, IDQ delivery, microcode-sequencer interaction, and undelivered-uop accounting.
- Important symbols/configuration: key families are `BACLEARS.*`, `DSB2MITE_SWITCHES.*`, `DSB_FILL.*`, `ICACHE.*`, `IDQ.*`, `IDQ_UOPS_NOT_DELIVERED.*`, and `INSTS_WRITTEN_TO_IQ.*`. Several entries rely on `CounterMask`, `EdgeDetect`, or `Invert`, which materially change semantics from raw event counts.
- Dependencies/integration: standard core PMU consumption, but many later metrics depend on these exact symbolic names, especially `IDQ_UOPS_NOT_DELIVERED.CORE`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `IDQ.MS_*`, and `BACLEARS.ANY`.
- Integration role: this file is the raw frontend input set for topdown analysis of fetch bandwidth, fetch latency, DSB coverage, branch resteers, and microcode-switch costs.
- Risks: many events are derived from the same base event with different `CounterMask`/`Invert` combinations, so parsers or hand-transcriptions that drop modifiers will produce wrong semantics. The `IDQ` family also mixes cycles, occurrences, and uops under very similar names.
- Study notes: a good study path is delivery source (`DSB`, `MITE`, `MS`), switch penalties (`DSB2MITE`, `MS_SWITCHES`), starvation (`IDQ.EMPTY`, `IDQ_UOPS_NOT_DELIVERED.*`), then raw fetch structures (`ICACHE`, `BACLEARS`).
