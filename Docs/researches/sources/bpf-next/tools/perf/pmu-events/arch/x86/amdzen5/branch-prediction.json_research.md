# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/branch-prediction.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/branch-prediction.json`
- Purpose: focused Zen 5 branch-prediction/TLB-fetch table rather than a full core PMU set.
- Important symbols/config: ITLB miss/hit families `bp_l1_tlb_miss_l2_tlb_*` and `bp_l1_tlb_fetch_hit.*`, predictor activity `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, and redirect outcomes `bp_redirects.*`.
- Dependencies/integration/risks: the vocabulary closely follows Zen 4, so later Zen 5 metrics can likely reuse familiar naming patterns; `bp_redirects.all` omits an explicit `UMask`, which is a visible ambiguity for strict consumers and worth checking against the PMU schema/parser behavior.
