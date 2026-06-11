# Research: sources/bpf-next/drivers/gpu/drm/tegra/uapi.h

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/uapi.h`
- Purpose: shared internal declarations for Tegra DRM UAPI state and ioctl entry points.
- Important symbols:
  - `struct tegra_drm_file` with `legacy_contexts`, `lock`, `contexts`, `syncpoints`
  - `struct tegra_drm_mapping` with refcount, pinned `host1x_bo_mapping`, BO handle, and IOVA range
  - Prototypes for all channel/syncpoint ioctls and cleanup helpers
- Dependencies: DMA types, `idr`, `kref`, `xarray`, DRM core types.
- Integration role: the common contract between Tegra DRM file-private state, `uapi.c`, and `submit.c`.
- Risks: mixing legacy/new state in one struct means future changes must preserve both lifetime domains.
- Study notes: `iova_end` is stored explicitly, which is useful for later relocation or firewall bounds checks even though this subset does not fully enforce it.
