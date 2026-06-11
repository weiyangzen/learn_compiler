# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_resource_priv.h

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_resource_priv.h`
- Purpose: private declarations for the generic resource framework.
- Important symbols: `struct vmw_user_resource_conv` maps TTM base objects to typed `vmw_resource`s; `struct vmw_res_func` is the per-resource-type vtable covering create/destroy/bind/unbind/dirty/clean operations; `struct vmw_simple_resource_func` extends that for “simple resource” ioctl helpers.
- Configuration/constants: `VMW_IDA_ACC_SIZE` documents estimated extra memory for ida/idr-style storage; `enum vmw_cmdbuf_res_state` classifies staged resource operations.
- Dependencies/integration: foundational header for `vmwgfx_resource.c`, `vmwgfx_shader.c`, `vmwgfx_so.c`, and `vmwgfx_simple_resource.c`.
- Risks/study notes: comments document the expected contract for each callback; reading this file first helps interpret almost every other vmwgfx resource implementation.
