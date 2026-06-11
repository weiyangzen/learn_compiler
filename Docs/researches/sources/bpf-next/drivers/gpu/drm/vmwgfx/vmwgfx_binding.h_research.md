# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_binding.h

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_binding.h`
- Purpose: declares binding types, per-binding metadata structs, and the binding-state management API.
- Important symbols:
  - `enum vmw_ctx_binding_type`: shader, RT, texture, CB, DX variants, UAVs, stream output, etc.
  - `struct vmw_ctx_bindinfo`: common node linking a binding into both the owning context list and the bound resource list.
  - derived metadata structs (`*_tex`, `*_shader`, `*_cb`, `*_view`, `*_so_target`, `*_vb`, `*_ib`, `*_uav`, `*_so`) carry command reconstruction data.
  - `struct vmw_dx_shader_bindings`: per-shader storage plus dirty tracking for SRVs.
  - API surface for add/commit/scrub/kill/rebind/allocation and `vmw_binding_dirtying()`.
- Dependencies: SVGA3D register definitions, `struct vmw_resource`, Linux list and bitmap macros.
- Integration role: shared contract between context code, resource code, and `vmwgfx_binding.c`; resource lists in `vmw_ctx_bindinfo` let one resource fan out to many contexts.
- Risks:
  - bindings hold non-refcounted `ctx`/`res` pointers by design; lifetime safety relies on external locking and destruction ordering.
  - `VMW_MAX_VIEW_BINDINGS` and array extents are ABI-relevant assumptions paired with build asserts in the C file.
- Study notes: the header shows which binding kinds are considered first-class by the manager; each struct only stores enough data to reconstruct hardware bind/unbind commands.
