# Research: sources/bpf-next/include/drm/drm_ioctl.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_ioctl.h`
- Purpose: core DRM ioctl descriptor/header. It standardizes ioctl handler typedefs, permission flags, descriptor tables, and dispatcher entry points.
- Important symbols: `drm_ioctl_t`, `drm_ioctl_compat_t`, `enum drm_ioctl_flags`, and `struct drm_ioctl_desc`. `DRM_IOCTL_DEF_DRV()` is the table-construction macro used by drivers to populate per-driver command arrays.
- Dependencies/integration: tied to Linux ioctl encoding (`asm/ioctl.h`) and DRM file/device objects. Public entry points are `drm_ioctl()`, `drm_ioctl_kernel()`, `drm_compat_ioctl()`, `drm_ioctl_flags()`, plus trivial handlers `drm_noop()` and `drm_invalid_op()`.
- Integration role: this header is the policy layer between driver ioctl implementations and common DRM dispatch. Flags distinguish authentication, master-only, root-only, and render-node-allowed behavior.
- Risks/study notes: authorization semantics matter more than mechanics here. `DRM_AUTH` and `DRM_RENDER_ALLOW` are expected to be paired for render-capable ioctls; misuse would expose privileged ioctls on render nodes or incorrectly deny them.
