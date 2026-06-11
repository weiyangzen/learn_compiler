# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.h

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.h`
- Purpose: small public interface for the DCN301 resource pool.
- Important symbols/configuration: exports `dcn3_01_ip` and `dcn3_01_soc` DML globals, defines wrapper struct `dcn301_resource_pool { struct resource_pool base; }`, and declares `dcn301_create_resource_pool()`.
- Dependencies/integration: consumers include this header to construct a DCN301 pool and to access the shared DML bounding-box/IP data used by FPU bandwidth code.
- Risks/study notes: the header exposes mutable global tuning state rather than opaque accessors, which tightly couples callers to DML internals.
