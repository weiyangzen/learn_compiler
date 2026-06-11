# Research: sources/bpf-next/drivers/net/phy/mediatek/mtk-2p5ge.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/mtk-2p5ge.c`
- Purpose: driver for MediaTek built-in 2.5GbE PHY on MT7988, including firmware download, MediaTek-specific autoneg/status handling, rate-matching semantics, and LED control through shared helper APIs.
- Important symbols/config: PHY ID `MTK_2P5GPHY_ID_MT7988`, firmware constants (`MT7988_2P5GE_PMB_FW*`), MCU CSR region and `MD32_EN_CFG`, vendor/MMD register bits for LPI and firmware host commands, `PHY_AUX_CTRL_STATUS` speed decoding, and the `mtk_2p5gephy_driver[]` registration.
- Dependencies: firmware loader, direct MMIO (`ioremap`, `readw/writew`, `writel`) into PHY memory regions, phylib Clause 45 helpers, and MediaTek shared helpers from `"mtk.h"` for token-ring tweaks and LED operations.
- Integration role: `probe()` patches `mmds_present`, loads firmware into the PHY MCU, sets LED defaults/pinctrl, allocates private state, and initializes shared LED bookkeeping. `config_init()` validates `PHY_INTERFACE_MODE_INTERNAL`, enables downshift, and applies MediaTek-specific DSP/NP tuning. `read_status()` intentionally uses C22 link update plus vendor speed register because the PHY raises C45 link too early.
- Risks: firmware loading is hardware-coupled and uses hardcoded MMIO addresses/sizes; failures or mismatched firmware size abort probe. Several MDIO writes in firmware load path ignore return values. The code assumes internal interface only.
- Study notes: the key nonstandard behavior is the firmware path plus mixed C45/C22 management: C45 for abilities/aneg, C22/vendor regs for 1000Base-T advertisement and resolved link speed.
