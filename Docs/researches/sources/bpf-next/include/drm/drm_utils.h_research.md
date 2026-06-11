# Research: sources/bpf-next/include/drm/drm_utils.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_utils.h`
Purpose: miscellaneous DRM utility prototypes also intended for non-DRM consumers such as fbdev drivers. Important symbols: panel orientation quirk lookup, panel backlight quirk lookup via `drm_panel_backlight_quirk`, and `drm_timeout_abs_to_jiffies()`. Dependencies: DRM EDID type and basic kernel types. Integration role: centralizes policy/quirk lookup and timeout conversion that should stay outside narrower DRM subsystems; risks are that quirks are data-driven elsewhere, so behavior is opaque from this header alone. Study notes: pair with the quirk tables to understand matching scope.
