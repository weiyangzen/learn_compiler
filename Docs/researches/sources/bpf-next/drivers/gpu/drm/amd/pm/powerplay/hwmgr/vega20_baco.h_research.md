# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.h

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.h`
Purpose: public header for Vega20 BACO helpers.

Important symbols/configuration:
- Declares `vega20_get_bamaco_support()`, `vega20_baco_get_state()`, `vega20_baco_set_state()`, and `vega20_baco_apply_vdci_flush_workaround()`.

Dependencies:
- Includes `hwmgr.h` and `common_baco.h` for `enum BACO_STATE`.

Integration role:
- Exposes the BACO control surface used by higher-level Vega20 power management code.

Risks:
- Minimal declarative header; correctness depends entirely on the implementation and shared `BACO_STATE` ABI.

Study notes:
- Pair with `vega20_baco.c`; this file only defines the callable interface.
