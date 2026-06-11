# Research: sources/bpf-next/include/uapi/drm/pvr_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/pvr_drm.h`
- Purpose: PowerVR DRM UAPI header defining the userspace ABI for device queries, BO lifecycle, VM/context management, free lists, HWRT datasets, and job submission.
- Important symbols/configuration: `struct drm_pvr_obj_array` and `DRM_PVR_OBJ_ARRAY()` establish versioned indirect-array passing; `PVR_IOCTL()` builds ioctl numbers; the top-level ABI rules are unusually strict about type alignment, 64-bit struct padding, zeroed explicit/implicit padding, and unions only at struct tail.
- Core ABI surface: `DRM_IOCTL_PVR_DEV_QUERY` multiplexes typed queries via `enum drm_pvr_dev_query`; resource ioctls cover BOs, VM contexts, execution contexts, free lists, HWRT datasets, and `DRM_IOCTL_PVR_SUBMIT_JOBS`; many structs encode reserved fields that must be zero.
- Dependencies/integration: depends on `drm.h`, `<linux/const.h>`, and fixed-width Linux types; integrates with GEM-style handles, GPU virtual addresses, syncobj/timeline syncobj semantics (`drm_pvr_sync_op`), and driver-reported heap/static-data layouts that userspace must honor for mapping and submission.
- Risks/study notes: ABI fragility is the main theme. Callers must validate flag masks, heap bounds, page alignment, context/job-type compatibility, and zero all padding/unused union space. Good study anchors are the array versioning pattern, `DEV_QUERY` discovery flow, and how `drm_pvr_job` ties sync ops, command streams, and HWRT references together.
