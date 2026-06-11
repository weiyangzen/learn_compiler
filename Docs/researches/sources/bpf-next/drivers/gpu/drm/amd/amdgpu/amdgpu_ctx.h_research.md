# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.h

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.h`
Purpose: context manager data structures and exported context APIs.

Important symbols/configuration:
- `AMDGPU_MAX_ENTITY_NUM` is 4.
- `struct amdgpu_ctx_entity` wraps `drm_sched_entity` plus sequence/fence history.
- `struct amdgpu_ctx` stores refcount, reset counters, priorities, stable pstate, guilt flag, preamble state, VM generation, RAS counters, manager pointer, and entity matrix.
- `struct amdgpu_ctx_mgr` owns the device, lock, IDR of handles, and per-IP time accounting.
- Exports getters, fence helpers, ioctl, priority override, manager init/fini/usage, and wait-prev-fence.

Dependencies:
- `amdgpu_ring.h` and kernel time/types.

Integration role:
- Structural contract used by CS submission, ioctl dispatch, and scheduler interaction.

Risks:
- The entity matrix dimensions are asymmetric: compile-time max is 4, but actual valid count per HW IP comes from `amdgpu_ctx_num_entities`.

Study notes:
- Useful to keep open while reading CS code because parser state stores `struct amdgpu_ctx *`.
