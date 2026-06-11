# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/load-store.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/load-store.json`
Purpose: Zen 5 load/store subsystem event catalog spanning dispatch, fill source locality, DTLB misses, prefetch activity, misalignment, MAB pressure, and TLB flushes.

Important symbols/configuration: central families are `ls_dispatch.*`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_l1_d_tlb_miss.*`, `ls_sw_pf_dc_fills.*`, and `ls_hw_pf_dc_fills.*`. The file also exposes `ls_not_halted_cyc` and `ls_not_halted_p0_cyc.p0_freq_cyc`, which serve as time/reference denominators. `ls_alloc_mab_count` is an occupancy-style counter.

Dependencies/integration: `pipeline.json` uses `ls_not_halted_cyc`; `recommended.json` uses many locality fill counters plus DTLB/TLB flush counters. This file is one of the main metric backbones.

Risks: visible typo `BriefDescript6ion` on `ls_inef_sw_pref.all` may break tooling that expects `BriefDescription`. Locality categories are subtle: `near_cache`, `far_cache`, `dram_io_near`, `dram_io_far`, and `alternate_memories` are distinct and reused across demand/prefetch families.

Study notes: demand fills, any fills, software-prefetch fills, and hardware-prefetch fills share the same locality vocabulary; learn that vocabulary once and reuse it.
