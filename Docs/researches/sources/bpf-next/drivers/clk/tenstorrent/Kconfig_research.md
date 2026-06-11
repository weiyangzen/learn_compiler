# Research: sources/bpf-next/drivers/clk/tenstorrent/Kconfig

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/tenstorrent/Kconfig`
- Adds the `TENSTORRENT_ATLANTIS_PRCM` build option for the Atlantis PRCM clock controller as a tristate, defaulting on `ARCH_TENSTORRENT`.
- It depends on `ARCH_TENSTORRENT || COMPILE_TEST` and selects `REGMAP_MMIO`, `AUXILIARY_BUS`, and `MFD_SYSCON`, which matches the implementation’s regmap-based MMIO access and auxiliary reset-device creation.
- Integration is straightforward Kconfig gating for the Atlantis driver; study note is that the help text scopes support to multiple controller domains, but the visible C driver currently only matches the RCPU PRCM block.
