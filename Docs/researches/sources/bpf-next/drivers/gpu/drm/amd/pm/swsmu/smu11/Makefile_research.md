# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/Makefile

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/Makefile`
Purpose: build wiring for the SMU11 manager subcomponent. It defines `SMU11_MGR`, prefixes those object names with `$(AMD_SWSMU_PATH)/smu11/`, and appends them to `AMD_POWERPLAY_FILES`, so integration is purely Kbuild aggregation. Risk is straightforward: add/remove source files here or they will be silently excluded/included from the powerplay build.
