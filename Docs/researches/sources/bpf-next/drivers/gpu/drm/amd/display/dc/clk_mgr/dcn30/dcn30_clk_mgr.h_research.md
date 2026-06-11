# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.h

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.h`
DCN3 header that mixes public prototypes with fallback register-field definitions. It is integration glue for constructors and SMU/DENTIST support, but the embedded register macros are ABI-sensitive and can drift from generated headers.
