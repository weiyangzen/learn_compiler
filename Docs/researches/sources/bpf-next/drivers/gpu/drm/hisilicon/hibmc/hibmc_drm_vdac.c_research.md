# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_vdac.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_vdac.c`
- Purpose: DRM connector/encoder setup for Hibmc analog VGA output with DDC-based mode discovery.
- Important symbols/config: EDID path falls back to `drm_add_modes_noedid()` and prefers 1024x768; encoder `mode_set` simply enables panel-output control bits in `HIBMC_DISPLAY_CONTROL_HISILE`.
- Dependencies: I2C/DDC helper from `hibmc_drm_i2c.c`, DRM connector/encoder helpers, Hibmc register definitions.
- Integration role: second output path beside DP, attached to the single Hibmc CRTC.
- Risks/study notes: no hotplug GPIO/IRQ logic, only polling; output enable is coarse and does not appear to manage disable sequencing explicitly beyond connector teardown.
