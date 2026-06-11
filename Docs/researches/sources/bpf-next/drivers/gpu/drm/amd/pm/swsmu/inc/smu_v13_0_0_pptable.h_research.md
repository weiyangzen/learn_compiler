# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_0_pptable.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_0_pptable.h`
Purpose: packed PowerPlay table format for SMU 13.0.0/Navi21-style boards. Important symbols are OD feature/setting enums including per-zone GFX voltage offsets, `smu_13_0_0_overdrive_table`, and `smu_13_0_0_powerplay_table` with a large reserved region before embedded `PPTable_t`. Integration role is BIOS/PMFW contract for v13 boards; risks are padding/alignment sensitivity (`padding`, `padding1`) and the manually maintained 16-bit feature mask count.
