# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_binding.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_binding.c`
- Purpose: tracks context-to-resource bindings so they can be scrubbed when resources or contexts are swapped out, then rebound later.
- Important symbols:
  - `struct vmw_ctx_binding_state`: per-context state containing fixed storage for every bind slot, dirty bitmaps, and a scratch command buffer.
  - `struct vmw_binding_info` plus `vmw_binding_infos[]`: table-driven mapping from binding type to slot storage and scrub function.
  - state management: `vmw_binding_add()`, `vmw_binding_state_commit()`, `vmw_binding_state_kill()/scrub()/reset()`, `vmw_binding_res_list_kill()/scrub()`, `vmw_binding_rebind_all()`.
  - emit/scrub paths: per-binding scrubbers either emit immediate commands (`shader`, `texture`, `ib`, `so`) or mark dirty for batched emission (`sr`, `dx_rt`, `so_target`, `vb`, `uav`).
  - batching helpers: `vmw_collect_*`, `vmw_emit_set_sr/rt/so_target/vb/uav/cs_uav`, `vmw_binding_emit_dirty()`.
- Dependencies: `vmw_ctx_bindinfo*` types from `vmwgfx_binding.h`, SVGA3D command structs, `VMW_CMD_RESERVE/CTX_RESERVE`, context lookup via `vmw_context_binding_state()`, resource binding lists.
- Integration role: central safety layer between guest-backed contexts/resources and SVGA device validation; context and cotable code call into it before unbind/destroy.
- Risks:
  - state is globally serialized elsewhere (`binding_mutex` per file comments), but this file itself assumes callers obey that contract.
  - many operations depend on fixed array layout plus `offsetof`; `vmw_binding_build_asserts()` guards some assumptions only.
  - `vmw_binding_emit_dirty_ps()` breaks on error but still returns `0`, so failures in `vmw_emit_set_sr()` are effectively dropped in this excerpt.
- Study notes: understand the two phases: mutate in-memory binding slots, then emit scrub/rebind commands either immediately or through deferred dirty-bit flushes.
