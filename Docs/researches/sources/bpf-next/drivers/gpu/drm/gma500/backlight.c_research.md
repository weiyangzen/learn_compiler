# Research: sources/bpf-next/drivers/gpu/drm/gma500/backlight.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/backlight.c`
Purpose: generic backlight wrapper around chip-specific `dev_priv->ops` callbacks. Important symbols: `gma_backlight_enable/disable/set`, backlight class ops (`gma_backlight_get_brightness`, `gma_backlight_update_status`), and `gma_backlight_init/exit`. Dependencies/integration: requires `drm_psb_private.ops->backlight_*`, ACPI native-backlight policy, and optionally `CONFIG_BACKLIGHT_CLASS_DEVICE`. Risks/study notes: update path clamps brightness minimum to 1%, not 0; if ACPI declines native control the driver still tracks internal backlight state but skips class-device registration.
