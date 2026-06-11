# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/memory.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/memory.json`
- Purpose: Zen 3 load/store, cache-fill source, TLB, prefetch, MAB, misalignment, and lock-related event catalog.
- Important symbols/config: `ls_dispatch.*`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_l1_d_tlb_miss.*`, `ls_tablewalker.*`, `ls_pref_instr_disp.*`, `ls_sw_pf_dc_fills.*`, `ls_hw_pf_dc_fills.*`, and `ls_alloc_mab_count`.
- Dependencies/integration/risks: `recommended.json` derives L1 fill, TLB, and access metrics from here; the file mixes speculative and non-speculative events, and several counters use vendor-defined composite masks or MergeEvent-sensitive semantics, especially `ls_alloc_mab_count`.
