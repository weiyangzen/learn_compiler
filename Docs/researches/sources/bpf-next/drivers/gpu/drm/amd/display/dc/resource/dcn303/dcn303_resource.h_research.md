# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.h

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.h`
- Purpose: lightweight public header for DCN303 resource construction and bounding-box update.
- Important symbols/configuration: exports `dcn3_03_ip`, `dcn3_03_soc`, `dcn303_create_resource_pool()`, and `dcn303_update_bw_bounding_box()`.
- Dependencies/integration: tied directly to DML-based bandwidth code and the DC core’s resource-pool factory.
- Risks/study notes: same tight coupling to shared mutable DML globals as the earlier headers.
