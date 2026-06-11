# Research: sources/bpf-next/drivers/soc/tegra/Makefile

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/Makefile`
- Purpose/integration: Build map for Tegra SoC support, always pulling `fuse/`, `cbb/`, and `common.o`, and conditionally adding flow controller, PMC, voltage couplers, and Tegra186 ARI support.
- Key details/risks: Symbol layering mirrors Kconfig closely; `obj-y += cbb/` means the CBB subtree is always entered, but that subtree itself filters objects via `CONFIG_SOC_TEGRA_CBB`. Study note: this file shows `pmc.o` exists elsewhere even though it is not part of this subset.
