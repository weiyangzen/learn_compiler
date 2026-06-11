# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_shader.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_shader.c`
- Purpose: shader resource management for both guest-backed shaders and DX/command-buffer-managed shaders, plus user ioctls.
- Important symbols: `struct vmw_shader` stores shader type/size/signature counts; `struct vmw_dx_shader` ties a shader to a context and cotable; `vmw_gb_shader_func` and `vmw_dx_shader_func` define two resource behaviors.
- Guest-backed path: `vmw_gb_shader_create()` allocates an id and emits `DEFINE_GB_SHADER`; `bind/unbind` attach or detach the backing MOB; `destroy` emits `DESTROY_GB_SHADER` and decrements FIFO resource accounting.
- DX path: creation mostly means “unscrub” previously committed shader state; `vmw_dx_shader_commit_notify()` tracks whether a shader became committed/removed through user command submission and mirrors cotable membership.
- Userspace integration: `vmw_shader_define_ioctl()` and `vmw_shader_destroy_ioctl()` expose shader creation/destruction; compat helpers (`vmw_compat_shader_add`, `vmw_shader_lookup/remove`) stage shaders in command-buffer resource managers keyed by shader id and type.
- Risks/study notes: shader-key packing reserves 20 bits for user id and 4 for type; DX shader destroy is intentionally `NULL` because cotable/context teardown is expected to handle it, so lifetime reasoning spans multiple modules.
