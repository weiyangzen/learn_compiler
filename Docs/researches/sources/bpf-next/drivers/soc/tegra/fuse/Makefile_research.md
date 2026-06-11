# Research: sources/bpf-next/drivers/soc/tegra/fuse/Makefile

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/Makefile`
- Purpose/integration: Build map for Tegra fuse/speedo support; always includes common fuse helpers and APBMISC access, then adds generation-specific fuse/speedo sources based on SoC family.
- Key details/risks: This subtree underpins `tegra_sku_info` and other SoC-identity logic consumed by files like `common.c` and the CBB code. Study note: the presence of shared `fuse-tegra30.o` plus per-family `speedo-*` objects shows a split between generic fuse access and SoC-specific calibration interpretation.
