# Research: sources/bpf-next/drivers/soc/sunxi/Kconfig

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/sunxi/Kconfig`
- Purpose/integration: Defines two built-in sunXi SoC support switches, `SUNXI_MBUS` and `SUNXI_SRAM`, both defaulting on for `ARCH_SUNXI`.
- Key details/risks: `SUNXI_MBUS` documents DMA-offset fixups for MBUS quirks; `SUNXI_SRAM` selects `REGMAP_MMIO`, signaling that the SRAM controller exposes syscon/regmap-facing registers. Study note: both are `bool`, so these drivers are intended as core SoC plumbing rather than unloadable modules.
