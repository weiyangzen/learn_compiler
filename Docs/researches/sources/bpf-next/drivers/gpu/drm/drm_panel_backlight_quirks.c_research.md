# Research: sources/bpf-next/drivers/gpu/drm/drm_panel_backlight_quirks.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_panel_backlight_quirks.c`
- Purpose: table-driven DMI/EDID quirks for panel backlight behavior when firmware-reported limits are wrong.
- Important symbols: `struct drm_get_panel_backlight_quirk`, static `drm_panel_min_backlight_quirks[]`, matcher `drm_panel_min_backlight_quirk_matches()`, exported lookup `drm_get_panel_backlight_quirk()`.
- Dependencies/configuration: uses DMI matching, EDID identification (`drm_edid_ident`, `drm_edid_match()`), and returns `struct drm_panel_backlight_quirk` containing fields like `min_brightness` and `brightness_mask`. Behavior is effectively disabled when `CONFIG_DMI` is off.
- Integration role: gives panel/backlight consumers a centralized way to override platform-specific brightness floor or masking quirks for specific laptops/handhelds.
- Risks: pure static match table means coverage is only as good as DMI and EDID specificity; some entries rely only on DMI and can be fragile if vendor strings change or are reused.
- Study notes: several OLED-related entries use `brightness_mask = 3`, distinct from minimum-brightness fixes; matching short-circuits on first table hit.
