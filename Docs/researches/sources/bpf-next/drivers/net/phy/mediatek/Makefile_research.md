# Research: sources/bpf-next/drivers/net/phy/mediatek/Makefile

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/Makefile`
- Purpose: object selection for MediaTek PHY drivers.
- Important symbols/config: `obj-$(CONFIG_MEDIATEK_2P5GE_PHY) += mtk-2p5ge.o`, `obj-$(CONFIG_MEDIATEK_GE_PHY) += mtk-ge.o`, `obj-$(CONFIG_MEDIATEK_GE_SOC_PHY) += mtk-ge-soc.o`, and `obj-$(CONFIG_MTK_NET_PHYLIB) += mtk-phy-lib.o`.
- Dependencies: direct mapping from Kconfig symbols to compilation units.
- Integration role: ensures shared helper library `mtk-phy-lib.o` can build independently of specific PHY frontends when selected.
- Risks: none beyond standard Kbuild coupling.
- Study notes: use this together with Kconfig to see which drivers rely on the shared MediaTek PHY helper layer.
