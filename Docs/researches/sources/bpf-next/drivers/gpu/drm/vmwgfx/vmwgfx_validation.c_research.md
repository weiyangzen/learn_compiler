# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_validation.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_validation.c`
- Purpose: implements the per-submit validation pipeline for vmwgfx resources and BOs: duplicate merging, temporary allocator, reservation, BO validation, resource validation, backup-buffer switching, fencing, and rollback/commit.
- Important symbols: `struct vmw_validation_bo_node`, `struct vmw_validation_res_node`, `vmw_validation_mem_alloc()`, `vmw_validation_add_bo()`, `vmw_validation_add_resource()`, `vmw_validation_res_reserve()/unreserve()`, `vmw_validation_bo_validate()`, `vmw_validation_res_validate()`, `vmw_validation_prepare()/revert()/done()`.
- Dependencies/integration: sits between execbuf-style callers and vmwgfx BO/resource core, using TTM execbuf reservation helpers, optional hash tables from `sw_context`, and resource dirty/switch-backup APIs.
- Risks/study notes: ordering matters: reserve resources, reserve BOs, validate BOs, validate resources, then either back off or commit. Duplicate merging, `coherent_count`, and resource context ordering (`resource_ctx_list` before `resource_list`) are the key subtle parts.
