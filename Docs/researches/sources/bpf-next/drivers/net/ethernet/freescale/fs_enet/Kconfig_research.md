# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/Kconfig

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/Kconfig`
Purpose: Kconfig entry points for the legacy Freescale `fs_enet` family and its MDIO helpers. Important symbols/config: top-level `CONFIG_FS_ENET`, capability toggles `FS_ENET_HAS_SCC/FCC/FEC`, platform-specific `FS_ENET_MPC5121_FEC`, and MDIO modules `FS_ENET_MDIO_FEC`/`FS_ENET_MDIO_FCC`. Dependencies/integration: constrains build targets to `CPM1`, `CPM2`, or `PPC_MPC512x`; selects `MII`, `PHYLINK`, and `MDIO_BITBANG` as needed. Risks/study notes: build composition changes materially with SoC family, so source paths below are heavily `#ifdef`-gated.
