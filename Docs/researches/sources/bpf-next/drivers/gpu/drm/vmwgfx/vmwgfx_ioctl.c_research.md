# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ioctl.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ioctl.c`
- Purpose: miscellaneous user ioctl handlers for capability queries, 3D capability blob retrieval, present/present-readback, and related argument validation/copying.
- Important symbols/configuration: `vmw_getparam_ioctl()` exposes many ABI-visible feature bits and limits, including DX/SM level flags and the `gb_aware` side effect when `DRM_VMW_PARAM_MAX_MOB_MEMORY` is queried. `vmw_get_cap_3d_ioctl()` bounce-buffers the devcaps blob. Present ioctls copy clip rect arrays and operate under full modeset locking.
- Dependencies: DRM vmwgfx UAPI structs, KMS helpers (`vmw_kms_present`, `vmw_kms_readback`), framebuffer lookup, user resource lookup for surfaces, device cap helpers (`vmw_devcaps_*`), and overlay/display helpers.
- Integration role: this is a userspace-facing ABI edge. It translates simple queries into driver state and routes presentation-style calls into KMS/display backends with proper object lookup and fencing.
- Risks: some ioctls mutate per-file behavior (`gb_aware`) based on what userspace asked earlier; present paths trust copied clip counts/sizes after allocation and can be memory-heavy; full `drm_modeset_lock_all()` makes these operations broad and potentially contentious.
- Study notes: `vmw_getparam_ioctl()` is the ABI map worth skimming first because many later code paths key off the same flags. `vmw_present_ioctl()` and `vmw_present_readback_ioctl()` are thin wrappers over KMS operations once framebuffer/surface lookup succeeds.
