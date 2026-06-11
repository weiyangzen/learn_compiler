# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sony-acx565akm.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sony-acx565akm.c`
- Purpose: SPI DRM panel driver for Sony ACX565AKM and related MIPI-command-compatible panels, with integrated backlight and CABC sysfs controls.
- Important symbols/configuration: `struct acx565akm_panel` tracks detected panel model/revision, display ID, whether brightness/CABC are supported, guard timing state, and a registered backlight device. Detection uses `MIPI_DCS_GET_DISPLAY_ID` and display status.
- Core behavior: low-level SPI transfers use 9/10-bit command framing in `acx565akm_transfer()`. `acx565akm_power_on/off()` enforce documented sleep timing with `hw_guard_end/hw_guard_wait`, drive reset, exit/enter sleep, set display state, restore CABC, and sync backlight brightness.
- Dependencies/integration: DRM panel enable/disable/get_modes, legacy `backlight_device_register()`, custom sysfs attributes (`cabc_mode`, `cabc_available_modes`), SPI mode 3, GPIO reset.
- Backlight/CABC: brightness is driven with `MIPI_DCS_SET_DISPLAY_BRIGHTNESS` and `MIPI_DCS_WRITE_CONTROL_DISPLAY`; CABC reads/writes `0x55/0x56` and is only exposed if the detected panel supports it.
- Risks/study notes: this driver mixes panel control and backlight policy and still contains TODOs about modern backlight lifecycle; power timing is guarded manually with jiffies rather than runtime PM; detection and feature support are entirely ID-based.
