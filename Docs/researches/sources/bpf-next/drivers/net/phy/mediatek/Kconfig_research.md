# Research: sources/bpf-next/drivers/net/phy/mediatek/Kconfig

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/Kconfig`
- Purpose: Kconfig entries for MediaTek PHY support split into built-in 2.5G, external gigabit, and SoC gigabit PHY families, plus shared library symbol `MTK_NET_PHYLIB`.
- Important symbols/config: `CONFIG_MEDIATEK_2P5GE_PHY`, `CONFIG_MEDIATEK_GE_PHY`, `CONFIG_MEDIATEK_GE_SOC_PHY`, and hidden `CONFIG_MTK_NET_PHYLIB`.
- Dependencies: architecture gating differs by driver: built-in 2.5G depends on MediaTek ARM64 or `COMPILE_TEST`; SoC gigabit additionally depends on `NVMEM_MTK_EFUSE` for calibration-capable platforms and selects `PHY_PACKAGE`.
- Integration role: controls which object files from the MediaTek PHY directory build, and forces common helper library selection where needed.
- Risks: SoC PHY support is tied to efuse/NVMEM availability and architecture conditions; enabling the symbol on unsupported platforms is intentionally restricted.
- Study notes: the help text explains driver boundaries: 2.5G built-in firmware-loaded PHYs, non-built-in gig PHYs like mt7530/mt7531, and SoC-integrated PHYs needing calibration.
