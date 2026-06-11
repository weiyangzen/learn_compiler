# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dalsmc.h

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dalsmc.h`
Temporary protocol header for the DCN3 DAL-SMC message ABI. It defines `DALSMC_VERSION`, response codes, and message IDs for version queries, DRAM table transfer, hard min/max frequency control, DPM queries, display count, MALL refresh, DF C-state allow, PME, and SmartAccess; binary compatibility matters here, so stale constants would break runtime SMU communication without compile errors.
