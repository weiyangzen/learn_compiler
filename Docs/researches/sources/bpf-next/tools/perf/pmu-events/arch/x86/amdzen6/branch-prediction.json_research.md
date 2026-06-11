# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/branch-prediction.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/branch-prediction.json`
Purpose: Zen 6 branch-prediction and instruction-TLB event definitions, including frontend redirect causes.

Important symbols/configuration: ITLB path is `bp_l1_tlb_miss_l2_tlb_hit`, `bp_l1_tlb_miss_l2_tlb_miss.*`, and `bp_l1_tlb_fetch_hit.*`. Prediction/redirect behavior includes `bp_pipe_correct`, `bp_var_target_pred`, `bp_early_redir`, and `bp_fe_redir.*`.

Dependencies/integration: `amdzen6/pipeline.json` depends on `bp_fe_redir.resync` for bad-speculation splitting. The ITLB events are also natural dependencies for recommended/cache/TLB metrics, though no zen6 recommended file is present in this subset.

Risks: `bp_fe_redir.all` omits `UMask`, unlike its subevents, so it relies on implicit all-subevent encoding. Redirect, correction, and early-redirection events are easy to misuse because they are related but not interchangeable.

Study notes: the rename from Zen 5-style `bp_redirects` to Zen 6 `bp_fe_redir` matters for metric portability.
