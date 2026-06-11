# Research: sources/bpf-next/include/drm/drm_ras_genl_family.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_ras_genl_family.h`
Purpose: generic-netlink family lifecycle hooks for DRM RAS. Important symbols: `drm_ras_genl_family_register()` / `_unregister()` with no-op stubs when `CONFIG_DRM_RAS` is off. Dependencies: none beyond config. Integration role: core init/exit glue that exposes RAS data to userspace; risk is mostly build/config skew if code assumes registration always happens. Study notes: read with the RAS core and UAPI family definitions.
