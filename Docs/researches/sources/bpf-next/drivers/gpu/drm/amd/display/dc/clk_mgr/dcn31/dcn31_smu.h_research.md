# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.h

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.h`
Embedded PMFW driver-interface header for DCN3.1. It defines the large ABI surface: watermark row/table types, DPM clock tables, custom DPM/metrics structs, WCK ratios, transfer-table IDs, and SMU helper prototypes for clock, watermark, z-state, and DTB operations. Study note: this file is both protocol contract and local substitute for external firmware headers, so it is a high-risk synchronization point with PMFW.
