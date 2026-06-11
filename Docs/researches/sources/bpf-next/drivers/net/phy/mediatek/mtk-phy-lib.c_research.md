# Research: sources/bpf-next/drivers/net/phy/mediatek/mtk-phy-lib.c

Source group: `group-002696-f9adeaa05059`
Grouped report: `Docs/researches/groups/group-002696-f9adeaa05059_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/mtk-phy-lib.c`
- Purpose: Common MediaTek PHY support library. It implements token-ring debug register access, page helpers, and reusable LED hardware-control helpers.
- Important symbols/config:
  - Token-ring path: `__mtk_tr_access()`, `__mtk_tr_read()`, `__mtk_tr_write()`, `__mtk_tr_modify()`, plus page-switching wrapper `mtk_tr_modify()`.
  - Page helpers: `mtk_phy_read_page()`, `mtk_phy_write_page()`.
  - LED API: `mtk_phy_led_hw_is_supported`, `_get`, `_set`, `mtk_phy_led_num_dly_cfg`, `mtk_phy_hw_led_on_set`, `mtk_phy_hw_led_blink_set`, `mtk_phy_leds_state_init`.
  - Private state: LED mode is tracked in `struct mtk_socphy_priv::led_state` bits.
- Dependencies: PHY core raw ops (`__phy_read/__phy_write`), standard MMD helpers, netdev trigger enums (`TRIGGER_NETDEV_*`), MediaTek constants from `mtk.h`.
- Integration role: exported symbol library for MediaTek PHY drivers; `mtk-ge.c` consumes its page and token-ring helpers, and future MediaTek PHY drivers can reuse the LED control layer.
- Risks/study notes:
  - `mtk_tr_modify()` manually selects/restores a page and does not check `phy_select_page()`/`phy_restore_page()` failures.
  - LED state is mirrored in software and hardware; desynchronization is possible if outside code writes LED registers directly.
  - Several helpers collapse hardware errors into generic `-EIO`, which simplifies callers but hides exact failing registers.
