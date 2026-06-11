# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_processpptables.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_processpptables.h`
Purpose: export header for Vega20 PPTable init/fini hooks.

Important symbols/configuration:
- Declares `extern const struct pp_table_func vega20_pptable_funcs`.

Dependencies:
- Includes `hwmgr.h` for `pp_table_func`.

Integration role:
- Used by `vega20_hwmgr_init()` to connect PPT parsing lifecycle into generic PowerPlay.

Risks:
- None visible beyond dependence on the generic PPT interface shape.

Study notes:
- Small header; most value is knowing that PPT parsing is a pluggable per-ASIC service.
