# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.c`
Purpose: manages per-file GPU execution contexts, including entity creation, priority handling, stable pstate control, fence tracking, usage accounting, and context-related ioctls.

Important symbols/configuration:
- `amdgpu_ctx_num_entities[]` defines allowed ring counts per HW IP.
- Priority helpers: `amdgpu_ctx_priority_is_valid`, `amdgpu_ctx_to_drm_sched_prio`, `amdgpu_ctx_priority_permit`, `amdgpu_ctx_get_hw_prio`, `amdgpu_ctx_priority_override`.
- `amdgpu_ctx_init_entity()` lazily creates `drm_sched_entity` objects, selects schedulers, optionally disables load balancing for media engines, and installs the entity with `cmpxchg`.
- Fence accounting: `amdgpu_ctx_add_fence`, `amdgpu_ctx_get_fence`, `amdgpu_ctx_wait_prev_fence`, plus time accounting helpers.
- Stable pstate IOCTL support: `amdgpu_ctx_get_stable_pstate`, `amdgpu_ctx_set_stable_pstate`.
- Context lifecycle: `amdgpu_ctx_alloc`, `amdgpu_ctx_free`, `amdgpu_ctx_get`, `amdgpu_ctx_put`, `amdgpu_ctx_do_release`, `amdgpu_ctx_fini`.
- Query ioctls: `amdgpu_ctx_query` and `amdgpu_ctx_query2` surface reset, VRAM-lost, guilty, reset-in-progress, and RAS CE/UE flags.
- Manager ops: `amdgpu_ctx_mgr_init`, `amdgpu_ctx_mgr_entity_flush`, `amdgpu_ctx_mgr_usage`, `amdgpu_ctx_mgr_fini`.

Dependencies:
- DRM auth/master checks, DRM scheduler entities, AMDGPU VM generation, XCP scheduler selection, DPM performance control, RAS counters, and GPU reset state.

Integration role:
- Provides the context object referenced heavily by command submission.
- Encodes both software scheduling priority and hardware-ring priority routing.
- Tracks context reset/guilt state and per-IP time usage.

Risks:
- Lazy entity creation plus `cmpxchg` means duplicate temporary entities can be created and destroyed; changes must preserve race safety.
- Stable pstate ownership is globally serialized through `adev->pm.stable_pstate_ctx`; misordering can leave PM state pinned.
- Query2 deliberately returns cached RAS deltas and schedules delayed work rather than synchronous counts.

Study notes:
- The key mental model is: a context owns lazily created scheduler entities per IP/ring plus a ring-buffer of recent fences.
- Read `amdgpu_ctx_init_entity()` and `amdgpu_ctx_add_fence()` first; most later behavior builds on those.
