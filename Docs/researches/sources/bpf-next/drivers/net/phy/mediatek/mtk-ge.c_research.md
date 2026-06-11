# Research: sources/bpf-next/drivers/net/phy/mediatek/mtk-ge.c

Source group: `group-002696-f9adeaa05059`
Grouped report: `Docs/researches/groups/group-002696-f9adeaa05059_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/mtk-ge.c`
- Purpose: MediaTek Gigabit PHY driver for MT7530 and MT7531. It provides per-PHY `config_init` hooks and registers two `phy_driver` entries via `module_phy_driver()`.
- Important symbols/config:
  - IDs: `MTK_GPHY_ID_MT7530`, `MTK_GPHY_ID_MT7531`.
  - Shared init: `mtk_gephy_config_init()` enables HW downshift, adjusts token-ring DSP ready timing, relaxes LPI MSE thresholds, and sets near-echo offset using paged and MMD accesses.
  - MT7530-specific: `mt7530_phy_config_init()` additionally writes page `EXTENDED_3`, reg `RG_LPI_PCS_DSP_CTRL_REG11 = 0x4b`.
  - MT7531-specific: `mt7531_phy_config_init()` enables link-down power saving, tunes RX ADC bias, and sets TX pair B/D delays in both GBE and test mode registers.
- Dependencies: Linux PHY core (`phy_modify_paged`, `phy_modify_mmd`, `phy_set_bits`), shared MediaTek helpers from `mtk.h` / `mtk-phy-lib.c` (`mtk_tr_modify`, page read/write callbacks).
- Integration role: small model-specific front-end layered on common MediaTek helper code; page read/write callbacks are delegated to the common library.
- Risks/study notes:
  - Initialization is register-programming heavy and mostly unchecked; helper return values are ignored in several places.
  - Token-ring and vendor-MMD constants are magic-value driven; hardware errata context lives in comments, not structured abstractions.
  - Interrupts are explicitly delegated to the switch, not the PHY itself.
