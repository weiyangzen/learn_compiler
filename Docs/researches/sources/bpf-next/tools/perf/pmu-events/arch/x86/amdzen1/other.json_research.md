# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/other.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/other.json`
Small Zen 1 miscellaneous/decode-resource file. Important symbols are `ic_oc_mode_switch.*` and the `de_dis_dispatch_token_stalls0.*` family, which classify dispatch stalls by unavailable token/resource type. It integrates as low-level frontend/dispatch diagnostics outside the recommended preset set. Risks: all counters are stall-subclass selectors, so summing them blindly may double-count cycles with multiple blocking conditions. Study notes: token-stall categories are useful for microarchitectural tuning but need vendor-specific knowledge to interpret.
