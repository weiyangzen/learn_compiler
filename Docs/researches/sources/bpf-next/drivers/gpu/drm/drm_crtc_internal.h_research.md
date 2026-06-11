# Research: sources/bpf-next/drivers/gpu/drm/drm_crtc_internal.h

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_crtc_internal.h`
- Purpose: large private header for DRM core mode-setting internals, collecting prototypes used across DRM core implementation files but not exported to drivers.
- Important symbols/configuration: internal IOCTL handlers (`drm_mode_getcrtc`, `drm_mode_setcrtc`, `drm_mode_getconnector`, framebuffer/property/blob handlers, atomic ioctl), object/property utilities, register/unregister helpers for connectors/CRTCs/planes/encoders, EDID helpers, and optional panic support stubs gated by `CONFIG_DRM_PANIC`.
- Dependencies: broad forward declarations across DRM core, Linux `err.h`/types, config guards like `CONFIG_DRM_LOAD_EDID_FIRMWARE` and `CONFIG_DRM_PANIC`.
- Integration role: this is the internal linkage surface for the core DRM module. Source files in this subset include it to call each other without making those functions part of the external driver ABI.
- Risks: because it centralizes many internal entry points, signature drift or misuse can couple unrelated subsystems tightly. The config-guarded inline fallbacks are also ABI-shaping within the core build.
- Study notes: treat this as an index of DRM core responsibilities. It reveals which services are considered cross-file internals versus public `<drm/...>` APIs.
