# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.h

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.h`
- Purpose: companion header for SMU7 powertune/DIDT code.
- Important symbols/config: defines missing mask/shift constants for DIDT control/tuning fields, `POWERCONTAINMENT_FEATURE_*` bit flags, and a small set of indirect register offsets such as `ixGC_CAC_CNTL` and `ixDIDT_*_STALL_CTRL`.
- Dependencies/integration: provides the constants and public entry points consumed by `smu7_powertune.c` and other hwmgr code through `struct pp_hwmgr`.
- Risks/study notes: this is a thin ABI surface, so the main value is mapping magic constants used by the `.c` tables; the end comment `DGPU_POWERTUNE_H` does not match the actual guard macro, but that is cosmetic.
