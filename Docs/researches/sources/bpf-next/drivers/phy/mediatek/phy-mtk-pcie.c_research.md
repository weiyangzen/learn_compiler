# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-pcie.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-pcie.c`
- Purpose: MediaTek PCIe PHY driver that mainly restores software-loaded eFuse impedance values into PHY SIF registers during `phy_init()`.
- Important symbols: `mtk_pcie_phy_data` describes SoC lane count and whether software eFuse loading is supported; `mtk_pcie_lane_efuse` holds per-lane TX PMOS/TX NMOS/RX selections; `mtk_pcie_read_efuse()` reads `glb_intr` and per-lane `nvmem-cells`; `mtk_pcie_phy_init()` writes them back.
- Dependencies/integration: generic PHY `.init`, SIF MMIO resource named `"sif"`, optional nvmem provider, OF match currently only for `"mediatek,mt8195-pcie-phy"`.
- Risks: probe intentionally tolerates most eFuse-read failures except `-EPROBE_DEFER`/`-ENOMEM`, so systems may silently run without tuning; driver creates one PHY object even though register programming is per-lane.
- Study notes: this is less of a full PHY bring-up driver and more of a persistence/retuning layer that must be rerun after hardware reset or resume.
