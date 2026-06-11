# Research: sources/bpf-next/drivers/gpu/drm/sitronix/Makefile

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sitronix/Makefile`
Purpose: object-to-Kconfig mapping for Sitronix drivers. It shows ST7571 core built independently from `st7571-i2c`/`st7571-spi`, while ST7586/ST7735R/ST7920 are standalone modules; integration role is confirming the layering implied by Kconfig. Study note: the transport modules depend on exported symbols from the core module.
