# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_resource.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_resource.h`
- Purpose: declarations for link-resource accessors.
- Important symbols: `link_get_cur_res_map`, `link_restore_res_map`, `link_get_cur_link_res`.
- Dependencies: includes `link_service.h`.
- Integration role: small API surface used by link-service construction and link-selection logic.
- Risks: none in the header; semantics depend on mutable global DC state.
- Study notes: pairs naturally with `link_resource.c`; there is no policy in the header itself.
