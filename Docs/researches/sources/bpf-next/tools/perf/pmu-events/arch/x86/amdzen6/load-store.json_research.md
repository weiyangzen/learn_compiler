# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/load-store.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/load-store.json`
Purpose: Zen 6 load/store PMU catalog, preserving Zen 5’s locality-heavy fill accounting while renaming several event families.

Important symbols/configuration: key families remain `ls_dispatch.*`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_l1_d_tlb_miss.*`, `ls_sw_pf_dc_fills.*`, `ls_hw_pf_dc_fills.*`, `ls_not_halted_cyc`, and `ls_not_halted_p0_cyc.p0_freq_cyc`. Renames include `pure_ld/pure_st/ld_st`, `ls_st_commit_cancel.older_st_vis_dep`, `ls_mab_alloc.ls/hwpf/all`, and `alt_mem` instead of `alternate_memories`.

Dependencies/integration: `amdzen6/pipeline.json` uses `ls_not_halted_cyc`; the rest form the expected basis for cache/TLB locality metrics.

Risks: visible typo persists as `BriefDescript6ion` on `ls_inef_sw_pref.all`. Cross-generation formulas must account for renamed subevents like `l2_miss_all` vs Zen 5 `all_l2_miss`.

Study notes: conceptually it is the same locality model as Zen 5. Most migration work is name translation, not semantic relearning.
