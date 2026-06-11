# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.c

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.c`
- Purpose: DCN4/FAMS2 PMO implementation for three optimization families: DCC mcache admissibility, UCLK p-state strategy selection, Vmin/ODM tuning, and stutter reserved-vblank tuning.
- Important symbols: static base strategy tables per stream count (`base_strategy_list_*_display`), strategy expansion helpers (`expand_base_strategy`, `expand_variant_strategy`), stage entry points (`pmo_dcn4_fams2_initialize`, `*_init_for_*`, `*_test_for_*`, `*_optimize_for_*`), timing/scheduling evaluators (`build_synchronized_timing_groups`, `is_config_schedulable`, `build_pstate_meta_per_stream`).
- Dependencies: heavily coupled to `dml2_internal_shared_types.h` data layouts, `lib_float_math` helpers, PMO factory wiring, and SoC/IP capability fields such as blackout latencies, pipe counts, FAMS2 timing delays, DRR/SubVP limits.
- Integration role: fills `dml2_pmo_instance` function pointers, precomputes expanded p-state strategy lists into `init_data`, and mutates `display_configuation_with_meta.stage3/4/5` plus PMO scratch during top-level optimization phases.
- Risks: logic is index-sensitive and relies on shared array conventions; the single-stream ODM mcache path indexes `stream_descriptors[i]` while iterating planes, which is suspicious when `num_planes > 1`; scheduling validity is heuristic and complex, so regressions will be hard to localize.
- Study notes: the core mental model is “enumerate candidate per-stream p-state methods, reject by per-method capability/policy/scheduling, then apply the first surviving candidate while optionally increasing latency state.”
