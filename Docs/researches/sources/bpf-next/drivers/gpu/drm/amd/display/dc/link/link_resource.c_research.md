# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_resource.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_resource.c`
- Purpose: accessors for current link-resource mappings and HPO resource recycling state.
- Important symbols: `link_get_cur_link_res`, `link_get_cur_res_map`, `link_restore_res_map`.
- Dependencies: walks `dc->current_state->res_ctx.pipe_ctx[]` and uses DP encoding-format helpers to reason about HPO DP availability.
- Integration role: bridges global DC resource state and per-link logic, especially around limited HPO DP encoder availability.
- Risks: restoration logic mutates `verified_link_cap.link_rate` as a fallback policy when HPO resources are exhausted; that is a strong side effect for a resource helper.
- Study notes: the recycle-map logic is specifically about links that report 128b/132b capability but are not currently using it.
