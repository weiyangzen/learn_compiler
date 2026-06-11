# Research: sources/bpf-next/drivers/gpu/drm/radeon/Kconfig

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/Kconfig`
- Kconfig for the legacy Radeon DRM driver plus optional permanent userptr support.
- `DRM_RADEON` pulls in a broad dependency set: firmware loading, display helpers, TTM, power/backlight/HWMON, I2C, ACPI video/WMI glue, and optional fbdev.
- Integration role: reflects Radeon’s large hardware and platform surface compared with the smaller QXL/PL111 drivers.
- Study note: `DRM_RADEON_USERPTR` simply forces `MMU_NOTIFIER` so full userptr paths are always available when selected.
