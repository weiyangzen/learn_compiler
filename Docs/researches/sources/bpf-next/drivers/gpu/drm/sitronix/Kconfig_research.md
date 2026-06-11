# Research: sources/bpf-next/drivers/gpu/drm/sitronix/Kconfig

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sitronix/Kconfig`
Purpose: configuration surface for Sitronix DRM drivers. It splits reusable ST7571 core from I2C/SPI transports and separately exposes ST7586, ST7735R, and ST7920, selecting helpers like KMS, GEM SHMEM/DMA, MIPI DBI, and REGMAP; integration role is defining build/runtime feature combinations and module names. Risks/study notes: dependency differences matter materially, especially `MMU` for the shmem-based drivers and the transport/core split for ST7571 namespace exports.
