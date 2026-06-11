# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_lvds.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_lvds.c`
- Purpose: generic/Poulsbo LVDS support: panel power, backlight (PWM or I2C), mode validation/fixup, connector property handling, save/restore, and LVDS connector init.
- Key symbols/config: `psb_intel_lvds_set_brightness()` dispatches to I2C or PWM based on `dev_priv->lvds_bl->type`; `psb_intel_lvds_mode_fixup()` forces panel-native timings and pipe constraints; `psb_intel_lvds_init()` creates DDC and backlight I2C buses, connector/encoder objects, and discovers fixed modes from EDID/VBT/current hardware state.
- Dependencies/integration/risks: depends on VBT/backlight data, generic I2C helpers, runtime power wrappers, and connector properties from DRM core. Visible risks: property handling uses string comparisons on property names; several paths return `-1` rather than standard errno; init/cleanup is multi-stage and easy to misread.
