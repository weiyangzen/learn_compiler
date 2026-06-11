# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_validation.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_validation.h`
- Purpose: public interface and lightweight helpers for the vmwgfx validation subsystem.
- Important symbols: `VMW_RES_DIRTY_*` flags, `struct vmw_validation_context`, `DECLARE_VAL_CONTEXT`, `vmw_validation_has_bos()`, `vmw_validation_bo_reserve()`, `vmw_validation_bo_fence()`, `vmw_validation_align()`, and the exported prepare/done/revert/add APIs.
- Dependencies/integration: wraps TTM execbuf utilities and linux list/hashtable/ww-mutex types; every vmwgfx path that batches resources/BOs for submission uses this contract.
- Risks/study notes: `DECLARE_VAL_CONTEXT` sets up lists and duplicate-merging mode but not a hash table by itself; callers must understand when `merge_dups` without `sw_context` degrades to list scans.
