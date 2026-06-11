# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/branch.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/branch.json`
- Purpose: Zen 4 branch prediction and retired-branch table.
- Important symbols/config: speculative front-end signals `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, plus retired execution counters `ex_ret_brn*`, `ex_ret_ind_brch_instr`, `ex_ret_cond`, and new unconditional branch events `0x1c8/0x1c9`.
- Dependencies/integration/risks: `recommended.json` consumes `ex_ret_brn` and `ex_ret_brn_misp`; this file mixes speculative predictor activity with non-speculative retirement counts, so ratios must be built carefully.
