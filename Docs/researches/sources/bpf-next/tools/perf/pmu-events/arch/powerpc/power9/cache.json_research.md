# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/cache.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/cache.json`
Purpose: a small Power9 event slice labeled `cache.json`, but it mixes cache-source events with completion-stall, threshold, and marked-translation events. This is a curated subset rather than a strict “cache only” schema.

Important symbols: cache/instruction-source events like `PM_INST_FROM_ON_CHIP_CACHE`, `PM_INST_FROM_RL4`, `PM_INST_FROM_RL2L3_*`; stall events such as `PM_CMPLU_STALL_DMISS_L2L3`, `..._LMQ_FULL`, `..._LOAD_FINISH`, `..._LHS`; and a marked translation event `PM_MRK_DPTEG_FROM_L2_MEPF`. Dependencies are cross-file by name: several symbols here are later referenced by `metrics.json` CPI formulas.

Integration role: contributes base counters used to characterize cache hit/miss sourcing and stall reasons for Power9 perf analysis. It overlaps with broader event inventories in `frontend.json`, `memory.json`, `other.json`, and `pipeline.json`, so category boundaries are organizational rather than exclusive.

Risks: category drift is obvious here, which makes automated reasoning by filename alone unreliable; event-code formatting varies in hex width/case; the table is incomplete relative to the larger Power9 corpus, so consumers should not assume coverage of all cache-related counters from this file alone.

Study notes: read this file as a sampling of frequently used cache and CPI-stack ingredients. The two main threads are “where did a reload come from?” and “which pipeline condition stalled completion?”
