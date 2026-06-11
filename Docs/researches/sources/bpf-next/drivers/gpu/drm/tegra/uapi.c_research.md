# Research: sources/bpf-next/drivers/gpu/drm/tegra/uapi.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/uapi.c`
- Purpose: implements Tegra DRM channel/mapping/syncpoint ioctls and per-file lifetime management for the newer host1x-oriented UAPI.
- Important symbols:
  - Mapping lifetime: `tegra_drm_mapping_release()`, `tegra_drm_mapping_put()`
  - Context lifetime: `tegra_drm_channel_context_close()`, `tegra_drm_uapi_close_file()`
  - Ioctls: `tegra_drm_ioctl_channel_open/close/map/unmap/syncpoint_allocate/free/wait()`
  - Client lookup: `tegra_drm_find_client()`
- Dependencies: host1x channel/syncpoint/memory-context APIs, Tegra GEM lookup, xarray/kref, DRM timeout helpers, IOMMU capability checks, `uapi.h`.
- Integration role:
  - Creates `tegra_drm_context` objects keyed in `fpriv->contexts`.
  - Pins GEM BOs into engine-visible IOVA mappings consumed later by `submit.c`.
  - Allocates client-managed syncpoints that jobs can signal or wait on.
- Risks:
  - Context isolation is opportunistic: only enabled when IOMMU mapping exists and the client advertises `can_use_memory_ctx`.
  - `legacy_contexts` exists in `tegra_drm_file` but is unused here, so readers need to distinguish legacy and new UAPI state carefully.
- Study notes:
  - Locking is coarse at file level (`fpriv->lock`) while mapping/context object lifetime uses `kref`.
  - `channel_map` chooses DMA direction from user flags; that direction affects cache and ownership semantics of the pinned BO.
