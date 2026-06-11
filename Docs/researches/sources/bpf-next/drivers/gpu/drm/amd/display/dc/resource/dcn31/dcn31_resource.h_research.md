# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.h

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.h`
- Purpose: public API for DCN31 resource construction plus the extra bandwidth/encoder helpers that DCN31 exposes beyond earlier generations.
- Important symbols/configuration: `TO_DCN31_RES_POOL`, `struct dcn31_resource_pool`, declarations for bandwidth validation/DML helpers, DET-buffer query, encoder-switch update, and `dcn31_create_resource_pool()`. It also exports `dcn3_1_ip`.
- Dependencies/integration: callers can use these entry points to plug DCN31-specific bandwidth and encoder-switch behavior into the broader DC core.
- Risks/study notes: the trailing `#ifndef regPHYPLLF_PIXCLK_RESYNC_CNTL` block is explicitly temporary B0 register plumbing; that kind of compatibility shim is a likely maintenance hotspot.
