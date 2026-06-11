# Research: sources/bpf-next/include/uapi/drm/drm_mode.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/drm_mode.h`

- Purpose: core DRM/KMS userspace ABI for display modes, CRTCs, connectors, planes, framebuffers, atomic commits, properties, blobs, leasing, color management, and page flips.
- Important symbols: mode/type/flag constants (`DRM_MODE_TYPE_*`, `DRM_MODE_FLAG_*`), object type IDs (`DRM_MODE_OBJECT_*`), framebuffer flags (`DRM_MODE_FB_*`), page-flip/atomic flags, property flags (`DRM_MODE_PROP_*`), and many ioctl payload structs such as `drm_mode_modeinfo`, `drm_mode_fb_cmd2`, `drm_mode_atomic`.
- Dependencies/integration: includes `<linux/bits.h>`, `<linux/const.h>`, and `drm.h`; tightly coupled to `drm_fourcc.h` through `drm_mode_fb_cmd2.pixel_format` and `modifier[]`; many pointer fields are `__u64` user pointers for ioctl marshaling.
- ABI-sensitive areas: comments warn that mode flags must stay xrandr-compatible; two-call enumeration patterns recur (`GETPLANE`, `GETCONNECTOR`, `GETPROPERTY`, lease/blob APIs); atomic commit and AddFB2 rely on exact field ordering and zeroed unused entries.
- Risks: many fields are overloaded by flags or ioctl direction; hotplug races require retry loops; `modifier[]` looks per-plane but must be identical across planes; legacy and atomic interfaces coexist, so callers can mix concepts incorrectly.
- Study notes: the file is best understood as clustered UAPI domains: discovery/enumeration, display object metadata, framebuffer creation, cursor/pageflip paths, atomic/blobs/leasing, then color/HDR helpers and ARGB64 packing macros.
