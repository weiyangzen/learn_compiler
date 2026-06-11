# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/cyan_skillfish_ppt.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/cyan_skillfish_ppt.h`
Purpose: minimal declaration header exporting `cyan_skillfish_set_ppt_funcs`. It has no local structs or config beyond the include guard, so its integration role is just linking the ASIC-specific function-table installer into higher-level probe/setup code. Risk is minimal; study note is that nearly all Cyan Skillfish behavior lives in the `.c` file rather than shared header contracts.
