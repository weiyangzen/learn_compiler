# Research: sources/bpf-next/drivers/gpu/drm/tegra/submit.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/submit.c`
- Purpose: implements Tegra DRM channel job submission UAPI on top of host1x jobs, including user gather copying, relocation patching, syncpoint selection, command validation, pinning, runtime PM, and syncobj fence handling.
- Important symbols:
  - Private gather buffer object: `struct gather_bo` plus `gather_bo_ops`.
  - User copy/validation helpers: `alloc_copy_user_array()`, `submit_copy_gather_data()`, `submit_process_bufs()`, `submit_write_reloc()`.
  - Job construction: `submit_get_syncpt()`, `submit_job_add_gather()`, `submit_create_job()`.
  - Completion/lifetime: `release_job()`, `tegra_drm_ioctl_channel_submit()`.
- Dependencies: host1x BO/job/syncpoint APIs, DMA mapping/scatterlist, DRM syncobj and fence APIs, Tegra mapping/context structures from `uapi.h`/`submit.h`, firewall validator `tegra_drm_fw_validate()`.
- Integration role:
  - Consumes mappings created by `uapi.c`.
  - Produces `host1x_job` objects for engine clients exposed through Tegra DRM contexts.
  - Carries per-submit metadata (`tegra_drm_submit_data`) into firewall validation and job release cleanup.
- Risks:
  - `submit_write_reloc()` has an explicit `TODO` for checking `target_offset` bounds against the mapped BO; relocation patching currently trusts that offset.
  - `tegra_drm_ioctl_channel_submit()` treats any nonzero `dma_fence_wait_timeout()` result as failure, but success is normally positive; visible code suggests successful waits may be misreported as timeout.
  - If `host1x_fence_create()` returns `ERR_PTR`, code still falls through to `drm_syncobj_replace_fence(syncobj, fence)`, which looks unsafe.
  - Gather input is size-capped (`0x4000` bytes, `16383` words per gather), so large jobs must be split before reaching this layer.
- Study notes:
  - The trust boundary is narrow: userspace arrays are copied, relocation indices are bounds-checked into the copied gather buffer, then firewall validation runs before host1x submission.
  - Memory-context support and stream-ID fallback are handled late, after pinning and before powering the engine.
