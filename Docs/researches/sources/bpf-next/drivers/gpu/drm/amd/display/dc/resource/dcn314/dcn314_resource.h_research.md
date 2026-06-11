# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.h

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.h`
- Purpose: public interface for the DCN314 resource pool.
- Important symbols/configuration: exports `dcn3_14_ip`, `dcn3_14_soc`, `TO_DCN314_RES_POOL`, `struct dcn314_resource_pool`, `dcn314_validate_bandwidth()`, and `dcn314_create_resource_pool()`.
- Dependencies/integration: consumed by the DC core to instantiate the DCN314 backend and to reach the specialized bandwidth validator.
- Risks/study notes: the same pattern of exposing DML globals continues, so bandwidth tuning remains a shared-state concern.
