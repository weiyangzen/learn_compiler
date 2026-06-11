# Research: sources/bpf-next/include/uapi/drm/vgem_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/vgem_drm.h`
- Purpose: tiny virtual GEM synchronization UAPI exposing only fence attach and fence signal operations.
- Important symbols/configuration: ioctl numbers are `DRM_VGEM_FENCE_ATTACH` and `DRM_VGEM_FENCE_SIGNAL`; attach flags include `VGEM_FENCE_WRITE`; top-level operation flags are `DRM_VGEM_FENCE_ATTACH`/`DRM_VGEM_FENCE_SIGNAL` constants, not many richer capabilities.
- Core ABI surface: `drm_vgem_fence_attach` binds a fence to a GEM handle and returns `out_fence`; `drm_vgem_fence_signal` signals an existing fence by ID.
- Dependencies/integration: includes `drm.h`; integrates with GEM objects and fence IDs as a minimal cross-driver/test utility surface rather than a full rendering ABI.
- Risks/study notes: because the ABI is so small, semantics live almost entirely in naming and caller discipline. The main thing to study is how fence attach/signal can be used as a test or synchronization shim around GEM objects.
