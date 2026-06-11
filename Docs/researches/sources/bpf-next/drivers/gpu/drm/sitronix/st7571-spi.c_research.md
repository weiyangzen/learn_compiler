# Research: sources/bpf-next/drivers/gpu/drm/sitronix/st7571-spi.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sitronix/st7571-spi.c`
Purpose: minimal SPI transport for the shared ST7571 core. Key pieces are `devm_regmap_init_spi`, OF/SPI match tables, and the call-through to `st7571_probe/remove`; dependencies are SPI, regmap, and exported core symbols from `st7571.h`. Study note: almost all controller logic lives in the core, so this file is mainly about correct match-data selection and module wiring.
