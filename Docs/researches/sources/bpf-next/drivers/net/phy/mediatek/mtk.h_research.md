# Research: sources/bpf-next/drivers/net/phy/mediatek/mtk.h

Source group: `group-002696-f9adeaa05059`
Grouped report: `Docs/researches/groups/group-002696-f9adeaa05059_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/mtk.h`
- Purpose: Shared MediaTek PHY header defining page IDs, LED register layout, LED state bits, private structs, and exported helper prototypes.
- Important symbols/config:
  - Page/register definitions: `MTK_EXT_PAGE_ACCESS`, `MTK_PHY_PAGE_EXTENDED_*`, `MTK_PHY_AUX_CTRL_AND_STATUS`, `MTK_PHY_ENABLE_DOWNSHIFT`.
  - LED ON/BLINK register maps for vendor MMD 2.
  - Aggregated masks: `MTK_GPHY_LED_ON_SET`, `MTK_GPHY_LED_RX_BLINK_SET`, `MTK_GPHY_LED_TX_BLINK_SET`, and 2.5G variants.
  - Private state: `struct mtk_socphy_priv { unsigned long led_state; }`.
- Dependencies: assumes kernel `BIT()`/`GENMASK()` context via includers; prototypes depend on `struct phy_device`.
- Integration role: ABI-like contract between MediaTek PHY drivers and the common library; callers use these constants to build vendor register values consistently.
- Risks/study notes:
  - `MTK_GPHY_LED_TX_BLINK_SET` and `MTK_2P5GPHY_LED_TX_BLINK_SET` are defined with RX blink bits, which is visibly suspicious and worth verifying against datasheet/intent.
  - Header is minimal and intentionally couples drivers to raw register constants rather than typed abstractions.
