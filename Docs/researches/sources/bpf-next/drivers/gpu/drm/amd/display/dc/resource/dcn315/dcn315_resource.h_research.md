# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.h

Source group: `group-001443-52ccc7af65ea`
Grouped report: `Docs/researches/groups/group-001443-52ccc7af65ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.h`
- Purpose: minimal declaration layer for the DCN 3.1.5 resource pool type and constructor.
- Important symbols: `TO_DCN315_RES_POOL(pool)` downcasts from generic `resource_pool`; `extern struct _vcs_dpi_ip_params_st dcn3_15_ip;` exposes the DML IP parameter block used by the `.c` file; `struct dcn315_resource_pool` currently only embeds `struct resource_pool base`.
- Dependencies: only includes `core_types.h`, so it relies on common DC type definitions rather than pulling in implementation headers.
- Integration role: lets higher-level DC initialization code treat DCN 3.1.5 as a pluggable backend through `dcn315_create_resource_pool()`.
- Risks/study notes: the header is intentionally thin, but that means most behavior is hidden in the `.c` file and in the externally defined `dcn3_15_ip`; changes to the base struct layout or global DML symbol contract will ripple through this API.
