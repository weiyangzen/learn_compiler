# Research: sources/bpf-next/include/uapi/drm/tegra_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/tegra_drm.h`
- Purpose: mixed legacy and newer Tegra DRM UAPI covering GEM objects, syncpoints, host1x channel open/close/map/unmap, relocatable command submission, and explicit syncobj/syncpoint synchronization.
- Important symbols/configuration: legacy ioctls occupy `DRM_TEGRA_GEM_CREATE` through `...GEM_GET_FLAGS`; newer channel-based ioctls start at `DRM_COMMAND_BASE + 0x10`; mapping flags are `DRM_TEGRA_CHANNEL_MAP_READ/WRITE`; submit command types are `DRM_TEGRA_SUBMIT_CMD_GATHER_UPTR`, `...WAIT_SYNCPT`, `...WAIT_SYNCPT_RELATIVE`.
- Core ABI surface: legacy submit path uses `drm_tegra_submit` with arrays of syncpts, cmdbufs, relocs, and wait checks; newer submit path uses `drm_tegra_channel_submit` with mapping IDs, gather opcode streams, syncobj in/out, and a single syncpoint increment description/result.
- Dependencies/integration: depends on `drm.h`; integrates GEM handles with host1x class/channel contexts, syncpoint IDs, fence thresholds, and optional cache-coherency capability bits (`DRM_TEGRA_CHANNEL_CAP_CACHE_COHERENT`).
- Risks/study notes: there are two submission models in one header, so consumers must know which driver path they target. Many fields are opaque IDs rather than direct addresses. Study the transition from context-as-`__u64` legacy channels to newer 32-bit channel/mapping IDs, and note the explicit syncpoint lifecycle ioctls in the new API.
