# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/gpio.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/gpio.c`
Purpose: parses DCB GPIO tables and optional extended XPIO banks. Important symbols: `dcb_gpio_table/entry/parse/match`; parser handles pre-`0x40`, `0x40`, and `0x41+` packing differences and exposes normalized `dcb_gpio_func`. Dependencies/integration: uses `dcb_table()` and `dcb_xpio_table()`; init scripts and GPIO reset logic depend on these mappings. Risks/study: contains legacy fallback for DCB 2.2 TVDAC GPIOs; version-specific bitfield decoding is brittle.
