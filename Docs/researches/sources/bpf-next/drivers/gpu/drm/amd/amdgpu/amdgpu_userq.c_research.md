# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.c

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.c`
- Purpose: user-mode queue manager for create/free, mapping/unmapping/preemption/restore, hang detection, per-queue fence handling, VM validation for restore, suspend/resume/reset integration, and doorbell registration.
- Important symbols: `amdgpu_userq_create()`/`amdgpu_userq_ioctl()` implement the main API; `amdgpu_userq_detect_and_reset_queues()` escalates from per-queue reset to full GPU reset; `amdgpu_userq_start_hang_detect_work()` schedules timeout-based queue health checks; `amdgpu_userq_vm_validate()` revalidates BOs, userptr pages, PDEs, and eviction fences before restore; helper state transitions are centralized in `amdgpu_userq_{map,unmap,preempt,restore}_helper()`.
- Dependencies: DRM auth/runtime PM/exec, AMDGPU reset and VM subsystems, HMM/userptr support, doorbells, userq fence driver, eviction fence manager, and per-IP `adev->userq_funcs[]` implementations.
- Integration role: per-file/process queue manager layered on top of existing VM, BO, fence, and reset machinery. It keeps queue objects tied to a process VM, tracks doorbell-to-queue lookup in `adev->userq_doorbell_xa`, and coordinates with eviction/resume/reset flows.
- Risks: correctness depends on queue state transitions plus many cross-subsystem locks (`userq_mutex`, VM root BO reservation, reset-domain sem, xarray locks). Queue restoration is only safe after full VM/userptr revalidation; improper VA unmaps are treated as fatal enough to wait on eviction fences. Per-queue hangs can trigger full GPU reset if targeted reset fails or is unsupported.
- Study notes: follow one queue lifecycle end-to-end: validate user VAs -> pin doorbell BO -> create MQD/fence driver -> map -> fence/hang detection -> eviction/preempt -> restore -> destroy. The most complex logic is restore after eviction, especially `amdgpu_userq_vm_validate()` and its userptr/HMM retry path.
