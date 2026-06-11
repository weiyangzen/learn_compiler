# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pll.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pll.c`
Purpose: maps PLL logical IDs/registers and parses PLL limit tables. Important symbols: legacy mapping arrays (`nv04_pll_mapping`, etc.), `pll_limits_table()`, `pll_map_reg/type()`, `nvbios_pll_parse()` which fills `struct nvbios_pll` across versions `0x00`..`0x50`. Dependencies/integration: BIT `'C'`, BMP fallback, MMIO/VGA reads for refclk quirks, and consumers that compute/program clock PLLs. Risks/study: this file mixes table-driven and chipset-hardcoded fallback logic; version-specific fields are dense, and correctness depends heavily on chip generation.
