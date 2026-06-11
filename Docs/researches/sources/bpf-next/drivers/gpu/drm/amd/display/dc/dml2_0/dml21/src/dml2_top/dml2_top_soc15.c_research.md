# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.c

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.c`
- Purpose: main SOC15 DML2 orchestration layer: initialize subcomponents, run staged optimization, validate mcache, build programming, and derive mcache register programming.
- Important symbols: optimization-phase helpers (`dml2_top_optimization_*`), mcache algorithms (`dml2_top_mcache_calc_mcache_count_and_offsets`, `dml2_top_mcache_assign_global_mcache_ids`, `dml2_top_mcache_validate_admissability`), top entry points (`dml2_top_soc15_check_mode_supported`, `dml2_top_soc15_build_mode_programming`, `dml2_top_soc15_initialize_instance`).
- Dependencies: factories for MCG/DPMM/core/PMO, shared `display_configuation_with_meta`, core callbacks for `mode_support`/`mode_programming`, PMO stage callbacks, and float math helpers.
- Integration role: this is the execution spine of the DML2.1 pipeline. It sequences stage1 latency state search, stage2 mcache, stage3 p-state, stage4 vmin, stage5 stutter, then maps results into DPM and programming structures.
- Risks: mcache validation is stateful and subtle; `p0pass`/`p1pass` are initialized outside the per-plane loop, so stale success could leak across planes; `calculate_h_split_for_scaling_transform` fills outputs but never reports success for supported transforms; the stutter init wrapper writes through the `uclk_pstate` union arm before calling the stutter arm, which works only because the in/out structs are layout-compatible.
- Study notes: read this file as a generic optimization engine plus SOC15-specific mcache/programming logic. The `optimization_phase` abstraction is the key pattern reused across PMO stages.
