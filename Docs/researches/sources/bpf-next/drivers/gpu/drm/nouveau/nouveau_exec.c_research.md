# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_exec.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_exec.c`
Implements the newer EXEC ioctl path for VM_BIND/UVMM userspace. The file’s large doc comment is important: it defines the intended semantics for `DRM_NOUVEAU_VM_INIT`, `VM_BIND`, and `EXEC`, especially sparse mappings, deferred MMU programming, and syncobj-based async execution.

Core flow: `nouveau_exec_ioctl_exec()` validates ABI16 channel lookup and UVMM availability, copies user arrays (`nouveau_exec_ucopy()`), builds a `nouveau_exec_job`, and submits it to the Nouveau scheduler. `nouveau_exec_job_submit()` creates a fence and validates/locks GPUVM execution state; `nouveau_exec_job_run()` pushes IBs through GPFIFO and emits the HW fence; timeout kills the channel.

Dependencies are Nouveau job/scheduler abstractions, DRM GPUVM execution helpers, ABI16 channel ownership, fences, and GPFIFO submission. Integration role: this is the async execution counterpart to the UVMM/VM_BIND path, ensuring bind jobs and exec jobs compose through fences and scheduler credits.

Risks/study notes: the ioctl still depends on ABI16 channel tracking, so this “new” UAPI is not independent from legacy channel management. User-copy and bounds checks are explicit and worth following first when auditing security. Cleanup is split across `nouveau_job_*`, `kfree(exec_job->fence)`, and array frees, so ownership transfer after successful `nouveau_fence_emit()` is subtle.
