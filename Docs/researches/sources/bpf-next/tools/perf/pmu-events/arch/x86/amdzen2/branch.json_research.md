# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/branch.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/branch.json`
Zen 2 branch/frontend subset, similar to Zen 1 but with extra ITLB page-size masks. Important symbols are BTB correction, indirect prediction, decode redirect, `bp_l1_tlb_fetch_hit` with `if1g/if2m/if4k` splits, and `bp_tlb_rel`. It integrates with recommended ITLB and fetch-miss metrics. Risks: both unsuffixed and suffixed forms of `bp_l1_tlb_fetch_hit` coexist, so consumers need to know whether the base event means “all” or is just another maskable form. Study notes: this file shows Zen 2’s more explicit page-size decomposition.
