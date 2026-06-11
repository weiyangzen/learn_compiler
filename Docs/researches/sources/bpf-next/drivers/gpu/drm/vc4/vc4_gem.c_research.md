# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_gem.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_gem.c`
- **Purpose:** Implements gen4 VC4 GPU submission and memory-management control paths: CL submission, BO lookup/usecounting, fence attachment, hangcheck/reset, hang-state capture, wait ioctls, and GEM madvise.
- **Important symbols/config:** `vc4_submit_cl_ioctl()` is the main submission entry: validate flags, power up V3D, resolve BOs, honor input syncobj, build BCL/RCL, reserve BOs, create output fence, and queue the job. `vc4_queue_submit()` creates `struct vc4_fence`, updates dma-resv fences, links the job onto `bin_job_list`, and may kick execution. `vc4_hangcheck_elapsed()` + `vc4_reset_work()` implement progress-based GPU reset.
- **Dependencies:** DRM GEM DMA, `drm_exec` reservation locking, syncobj/fence APIs, V3D register access, shader/CL validation helpers (`vc4_validate_*`, `vc4_get_rcl`), perfmon helpers, and BO/cache helpers from other VC4 units.
- **Integration role:** This is the gen4 render backend behind most VC4-specific ioctls. It ties userspace job ABI (`drm_vc4_submit_cl`, waits, hang-state, madvise) to BO lifetime, V3D scheduling, and synchronization objects.
- **Risks:** High-complexity lifetime management. BO `usecnt`, GEM refs, `unref_list`, `bin_bo_used`, perfmon refs, and power refs all have to unwind correctly across success, validation failure, timeout, and reset. Hang-state capture explicitly warns that BO contents can still change after capture.
- **Study notes:** Read in this order: submission front door (`vc4_submit_cl_ioctl()`), BO lookup/reservation helpers, queueing/fence attach, then hangcheck/reset paths. The file shown only builds the BCL locally; final render CL creation is delegated to `vc4_get_rcl()`.
