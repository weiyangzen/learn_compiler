# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/other.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/other.json`
Zen 2 miscellaneous/frontend-dispatch diagnostics. Important symbols are `de_dis_uop_queue_empty_di0`, `de_dis_uops_from_decoder.*`, and two token-stall families `de_dis_dispatch_token_stalls1.*` and `de_dis_dispatch_token_stalls0.*` spanning integer, FP, branch buffer, load/store queue, AGU, and retire resources. It integrates as low-level dispatch-pressure observability, complementary to core retire counts. Risks: these are cycle-stall classifiers that may overlap or require microarchitectural context to use correctly. Study notes: compared with Zen 1, FP-specific dispatch-resource visibility is expanded.
