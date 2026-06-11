# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/branch.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/branch.json`
Small Zen 3 branch/frontend subset visible here. Important symbols are `bp_l1_btb_correct`, `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, `bp_l1_tlb_fetch_hit` with `if1g/if2m/if4k`, and `bp_tlb_rel`; descriptions are clearer than earlier generations, especially for indirect prediction and decode redirect. It integrates as the branch/ITLB raw-event layer for Zen 3. Risks: only the branch file is visible, so no conclusions should be drawn about full Zen 3 metric wiring from this subset alone. Study notes: nomenclature continues the Zen 2 model, with slightly improved prose and the same page-size ITLB decomposition.
