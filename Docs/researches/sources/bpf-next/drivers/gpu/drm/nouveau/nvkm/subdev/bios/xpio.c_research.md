# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/xpio.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/xpio.c`
Purpose: parses extended GPIO expander (XPIO) metadata referenced from the main GPIO table. Important symbols: `dcb_xpiod_table()`, `dcb_xpio_table()`, `dcb_xpio_parse()`. Dependencies/integration: layered on top of `dcb_gpio_table()` and used indirectly by GPIO parsing. Risks/study: `dcb_xpio_parse()` populates `info` but always returns `0x0000`, which looks like a likely bug or incomplete implementation.
