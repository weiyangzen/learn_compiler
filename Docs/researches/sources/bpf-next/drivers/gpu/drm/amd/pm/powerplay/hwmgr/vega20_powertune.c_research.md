# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_powertune.c

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_powertune.c`
Purpose: minimal power-limit/power-control helpers for Vega20.

Important symbols/configuration:
- `vega20_set_power_limit()` sends `PPSMC_MSG_SetPptLimit` only if SMU PPT feature is enabled.
- `vega20_validate_power_level_request()` compares requested TDP percentage adjustment against `platform_descriptor.TDPLimit`.
- `vega20_power_control_set_level()` applies signed `TDPAdjustment` through `PPSMC_MSG_OverDriveSetPercentage` when `PHM_PlatformCaps_PowerContainment` is set.

Dependencies:
- Uses `vega20_hwmgr` feature cache and SMU messaging helpers.
- Relies on generic `platform_descriptor` fields populated elsewhere.

Integration role:
- Called from DPM enable flow and via `pp_hwmgr_func.set_power_limit`.
- Bridges generic PowerPlay “power control” state into PPT/overdrive SMU commands.

Risks:
- `vega20_power_control_set_level()` keys off `PowerContainment`, while PPT power limit writes key off `GNLD_PPT`; mismatched caps/feature state could produce partial behavior.
- Validation only checks percentage limit, not absolute-value adjustment.

Study notes:
- Very small file; the substantive policy lives in platform-cap setup and PPT parsing, not here.
