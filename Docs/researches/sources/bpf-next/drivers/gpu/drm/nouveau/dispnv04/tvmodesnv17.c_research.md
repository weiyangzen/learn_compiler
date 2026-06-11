# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvmodesnv17.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvmodesnv17.c`
- Purpose: Static TV norm definitions, filter/rescaler math, TV state load/save helpers, and mode lists for NV17-era internal TV encoder paths.
- Important symbols/configuration: `nv17_tv_norm_names`, `nv17_tv_norms`, `nv17_tv_modes`, filter coefficient tables `fparams`, helpers `tv_setup_filter()`, `nv17_tv_state_save/load()`, `nv17_tv_update_properties()`, `nv17_tv_update_rescaler()`, `nv17_ctv_update_rescaler()`.
- Dependencies/integration: Consumed by `tvnv17.c`; uses `tvnv17.h` structures/macros, DFP FP-scaler registers for component-TV modes, and PTV register access helpers.
- Risks: Substantial empirical math and undocumented hardware behavior; filter coefficient generation is complex fixed-point polynomial logic that would be easy to break with refactors.
- Study notes: This file contains the signal-processing heart of NV17 TV output. Low-definition TV modes use PTV filters; component/CTV modes repurpose flat-panel scaling registers.
