# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.h

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.h`
Purpose: thermal/fan public header for Vega12 support code.

Important symbols/configuration:
- `struct vega12_temperature` container for multiple sensor domains.
- Alert and temperature range macros: `VEGA12_THERMAL_*`.
- Fan PWM mode constants `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM`.
- Extern declarations for thermal and fan-control entrypoints.

Dependencies:
- Includes only `hwmgr.h`.

Integration role:
- Shared declaration surface used by `vega12_hwmgr.c` and any other Vega12 powerplay modules needing thermal services.

Risks:
- `struct vega12_temperature` is declared but not visibly used in this subset.
- Header exposes APIs whose internals are partly stubbed/no-op in the `.c`, so interface completeness overstates implemented behavior.

Study notes:
- This file is mostly an API list; behavior details live in `vega12_thermal.c`.
