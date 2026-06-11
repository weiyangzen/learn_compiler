# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_pptable.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_pptable.h`
Purpose: generic/older SMU 13.0 PowerPlay table definition, closer to the v11-style layout with explicit power-saving clock table and optional partial-table exclusion. Important symbols are `SMU_13_0_PP_*` constants, OD enums with curve points, `smu_13_0_power_saving_clock_table`, and `smu_13_0_powerplay_table`. Integration role is shared table format for some v13 parts; risks are name/comment carryover from v11 and format revision `1` making it clearly distinct from later 13.0.x headers.
