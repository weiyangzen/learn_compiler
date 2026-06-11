# Research: sources/bpf-next/include/soc/tegra/fuse.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/fuse.h`
This header centralizes Tegra chip/fuse identification and SKU metadata. Key pieces are the SoC ID macros (`TEGRA20` through `TEGRA264`), selected fuse offsets, enums `tegra_revision` and `tegra_platform`, the global `struct tegra_sku_info`, and read helpers like `tegra_read_straps()`, `tegra_fuse_readl()`, `tegra_read_chipid()`, and `tegra_is_silicon()`. It depends only on core Linux types and integrates broadly across Tegra drivers that need silicon/revision/platform gating or fuse-derived calibration data. Risks/study notes: the global `tegra_sku_info` implies shared mutable platform state, many helpers degrade to zero/false/-ENODEV without `CONFIG_ARCH_TEGRA`, and callers must distinguish “not Tegra/not available” from real zero-valued hardware data.
