# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/cyan_skillfish_ppt.c

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/cyan_skillfish_ppt.c`
Purpose: Cyan Skillfish APU-specific PPT implementation with a much smaller surface focused on metrics, simple clock reporting, and a narrow OverDrive path for GFX clock/voltage. Important symbols are fixed tuning bounds (`CYAN_SKILLFISH_*`), persistent `cyan_skillfish_user_settings`, compact message/table maps, sensor/metrics helpers, OD edit logic converting mV to VID, and final `cyan_skillfish_ppt_funcs`; dependencies are SMU v11 common code plus `smu11_driver_if_cyan_skillfish.h`, `smu_v11_8_ppsmc.h`, and `smu_v11_8_pmfw.h`. Integration role is a simplified `pptable_funcs` provider for this APU-like target; risks are global static tuning state, hard-coded frequency/voltage ranges and magic VID sentinel, and “all features enabled” behavior in `cyan_skillfish_get_enabled_mask`.
