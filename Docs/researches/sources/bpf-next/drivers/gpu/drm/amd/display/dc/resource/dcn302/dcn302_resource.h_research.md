# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.h

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.h`
- Purpose: public declarations for DCN302 resource construction and bandwidth-box update.
- Important symbols/configuration: exports `dcn3_02_ip`, `dcn3_02_soc`, `dcn302_create_resource_pool()`, and `dcn302_update_bw_bounding_box()`.
- Dependencies/integration: the exported update function is part of the bandwidth-management path; the globals are the DML IP/SOC inputs used by that path.
- Risks/study notes: like DCN301, the header exposes global DML state directly.
