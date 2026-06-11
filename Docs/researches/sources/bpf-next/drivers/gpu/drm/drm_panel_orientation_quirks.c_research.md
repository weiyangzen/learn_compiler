# Research: sources/bpf-next/drivers/gpu/drm/drm_panel_orientation_quirks.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_panel_orientation_quirks.c`
- Purpose: DMI-based orientation quirk database for systems whose internal panels are mounted rotated relative to what firmware exposes.
- Important symbols: `struct drm_dmi_panel_orientation_data`, many reusable resolution/orientation descriptors, large `orientation_data[]` DMI table, exported `drm_get_panel_orientation_quirk()`.
- Dependencies/configuration: depends only on DMI and `drm_connector.h` enums by design, explicitly avoiding broader DRM dependencies so other subsystems like `efifb` can reuse it. Alternate stub returns `UNKNOWN` when `CONFIG_DMI` is off.
- Integration role: shared platform quirk source for early framebuffer and DRM drivers that need a corrected panel orientation before full display stack bring-up.
- Risks: many matches rely on generic DMI strings and therefore require BIOS date plus resolution filtering to avoid false positives; duplicate model families with different resolutions depend on caller passing correct panel dimensions.
- Study notes: resolution is part of the quirk key, not just metadata; `dmi_first_match()` iterates through all matching entries and BIOS-date filtering is applied after DMI match.
