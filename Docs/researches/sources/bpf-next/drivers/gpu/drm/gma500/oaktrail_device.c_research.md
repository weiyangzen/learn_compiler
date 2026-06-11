# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_device.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_device.c`
- Purpose: Oaktrail platform wiring layer: output init, backlight control, suspend/resume register save/restore, display island power gating, register map selection, and `psb_ops` definition.
- Key symbols/config: `oaktrail_output_init()` enables LVDS, HDMI, SDVO; `oaktrail_backlight_init()` and `oaktrail_set_brightness()` compute PWM from `core_freq`; `oaktrail_save_display_registers()`/`oaktrail_restore_display_registers()` capture pipe/palette/LVDS/overlay/DPST state; `oaktrail_chip_ops` binds all chip hooks.
- Dependencies/integration/risks: depends on `mid_chip_setup()`, GMBUS, HDMI setup, and many register macros; selected in PCI ID table for Oaktrail devices. Risks: output init logs “DSI is not supported” instead of handling MIPI despite MID fuse logic, and save/restore logic is heavily register-sequence dependent.
