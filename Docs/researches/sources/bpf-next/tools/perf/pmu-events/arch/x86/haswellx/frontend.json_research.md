# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/frontend.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/frontend.json`
Defines Haswell-EP/EX frontend events for branch resteers, I-cache stalls, DSB/MITE delivery, microcode-sequencer delivery, and frontend under-delivery to the allocation stage.

Important event families are `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. These map closely to high-level frontend metrics such as `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_ms_switches`, and `tma_frontend_bound`.

Integration role is direct and high-value: this file supplies most of the frontend raw counters referenced by [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json). It is the raw-event substrate for decomposing “frontend bound” into specific causes.

Main risks are semantic subtlety and errata. `IDQ` counters mix cycle-count and uop-count views, and some events rely on `CounterMask`, `EdgeDetect`, or `Invert` to change meaning significantly; several also carry `HSD135`. Study notes: learn the delivery pipeline order here: I-cache/BPU -> DSB/MITE/MS -> IDQ -> RAT; the event names mirror that path closely.
