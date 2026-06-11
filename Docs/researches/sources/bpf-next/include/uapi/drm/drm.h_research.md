# Research: sources/bpf-next/include/uapi/drm/drm.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/drm/drm.h`
Purpose: core cross-driver DRM UAPI header defining generic ioctls, shared structs, capabilities, syncobj APIs, GEM handle conventions, events, and ioctl-number macros.

- Important symbols/config: core typedefs (`drm_handle_t`, `drm_context_t`, etc.); classic legacy structs (`drm_version`, `drm_map`, `drm_dma`, `drm_lock`, AGP/SG types); GEM structs `drm_gem_close`, `drm_gem_open`, `drm_prime_handle`; capability ids `DRM_CAP_*` and client caps `DRM_CLIENT_CAP_*`; syncobj structs and flags; CRTC sequence/event structs; ioctl builders `DRM_IO*`; huge ioctl namespace from `DRM_IOCTL_VERSION` through syncobj and KMS ioctls; device-specific window `DRM_COMMAND_BASE..DRM_COMMAND_END`; event types `DRM_EVENT_*`.
- Dependencies: platform-dependent type imports (`linux/types.h` + `asm/ioctl.h` on Linux, BSD fallbacks otherwise); later includes `drm_mode.h`.
- Integration role: universal base contract for all DRM drivers, exposing object lifetimes, PRIME sharing, KMS, synchronization, capabilities probing, and extension slots for driver-specific ioctls.
- Risks: mixes very old legacy DMA/AGP APIs with modern GEM/KMS/syncobj APIs; consumers must know which subset a driver actually supports. GEM handle lifetime rules are subtle, especially around duplicate imports and `GETFB2`. Capability values are stable ABI and version-sensitive.
- Study notes: treat this as three layers: legacy DRM, modern GEM/PRIME/KMS, and synchronization/event infrastructure. Driver-specific headers in this work item build directly on these macros and base structs.
