# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.c`
Purpose: main AMDGPU command submission path. It parses userspace CS chunks, resolves contexts/entities, validates BOs and VM mappings, patches IBs, synchronizes dependencies, submits scheduler jobs, and exposes wait/fence conversion ioctls.

Important symbols/configuration:
- Parser lifecycle: `amdgpu_cs_parser_init` → `amdgpu_cs_pass1` → `amdgpu_cs_pass2` → `amdgpu_cs_parser_bos` → `amdgpu_cs_patch_jobs` → `amdgpu_cs_vm_handling` → `amdgpu_cs_sync_rings` → `amdgpu_cs_submit`.
- Pass 1 copies chunk metadata/payloads from userspace and performs coarse validation. Supported chunk IDs visible here include IB, FENCE, BO_HANDLES, dependency/syncobj variants, and CP gfx shadow.
- Job grouping is entity-based and bounded by `AMDGPU_CS_GANG_SIZE`; SR-IOV VFs reject gang submissions over size 1.
- `amdgpu_cs_parser_bos()` handles BO list acquisition, HMM userptr page acquisition/validation, `drm_exec` reservation, VM validation, move throttling, and user fence BO setup.
- Move throttling is driven by `amdgpu_cs_get_threshold_for_moves()` and `amdgpu_cs_report_moved_bytes()`, using `adev->mm_stats`.
- `amdgpu_cs_patch_ibs()` parses or patches IB contents in place depending on ring capabilities.
- `amdgpu_cs_vm_handling()` updates moved BOs, PRT, CSA VA, PDEs, and syncs on VM update fences.
- Submission adds dependencies between gang jobs, attaches reservation fences to BOs, records the leader fence in the context, and signals syncobjs.
- Wait/fence ioctls: `amdgpu_cs_wait_ioctl`, `amdgpu_cs_wait_fences_ioctl`, `amdgpu_cs_fence_to_handle_ioctl`.
- `amdgpu_cs_find_mapping()` is a critical helper for IB patching; it validates mapping ownership and can force contiguous VRAM placement.

Dependencies:
- DRM scheduler, syncobj, dma-fence, TTM/BO reservation, HMM/userptr, VM manager, BO lists, and AMDGPU context/job/ring APIs.
- Userspace ABI structs from `drm/amdgpu_drm.h`.

Integration role:
- Core userspace GPU submission ABI entrypoint.
- Connects per-file VM/context state with scheduler jobs and residency management.
- Heavily coupled to `amdgpu_ctx`, `amdgpu_vm`, `amdgpu_job`, TTM, and scheduler code.

Risks:
- Many early-return paths rely on `amdgpu_cs_parser_fini()` or manual mutex unlocks; lock/fence/resource lifetime bugs are easy here.
- Userptr invalidation races are handled by restart with `-EAGAIN`; callers and future changes must preserve that behavior.
- Gang submission, explicit sync, and VM updates interact in nontrivial ways; changing one without the others can break ordering.
- `amdgpu_cs_find_mapping()` can force VRAM contiguous allocation during submit-time patching, which is expensive and failure-prone.

Study notes:
- Treat this as a pipeline, not a monolith.
- `pass1/pass2` separate userspace ABI validation from resource/sync realization.
- The BO/VM phases are where most residency and synchronization complexity lives.
