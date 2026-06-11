# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/branch.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/branch.json`
Provides a very small AMD Zen 1 branch/frontend subset. Important symbols are `bp_l1_btb_correct`, `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, and `bp_l1_tlb_fetch_hit`, all encoded only by `EventCode` with little extra structure. It integrates with recommended metrics and event selection for branch prediction and ITLB behavior. Risks: the subset is sparse and omits masks/splits later generations add, so cross-generation comparisons must be normalized carefully. Study notes: AMD naming here is lowercase, unlike Intel’s uppercase dot-separated style.
