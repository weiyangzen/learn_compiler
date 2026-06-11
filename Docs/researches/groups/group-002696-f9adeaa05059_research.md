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

## `sources/bpf-next/drivers/net/phy/meson-gxl.c`
- Purpose: PHY driver for Amlogic Meson internal PHYs. One path handles Meson GXL with custom banked test-register access; another reuses SMSC PHY support for Meson G12A.
- Important symbols/config:
  - Banked register interface: `meson_gxl_open_banks()`, `meson_gxl_close_banks()`, `meson_gxl_read_reg()`, `meson_gxl_write_reg()` using `TSTCNTL/TSTREAD1/TSTWRITE`.
  - Init tuning: `meson_gxl_config_init()` programs fractional PLL registers in the BIST bank.
  - ANEG workaround: `meson_gxl_read_status()` validates completed autonegotiation by checking WOL-bank bit `LPI_STATUS_RSV12`, `MII_LPA`, and `MII_EXPANSION`; if the result looks corrupted it restarts autonegotiation.
  - Driver table: one entry for `0x01814400` (GXL internal PHY), one for `0x01803301` (G12A internal PHY using `smsc_phy_*`/`lan87xx_read_status`).
- Dependencies: Linux PHY core, SMSC PHY helpers (`smsc_phy_*`, `lan87xx_read_status`), `FIELD_PREP`, MII register definitions.
- Integration role: board/internal-PHY support for Amlogic SoCs, blending custom low-level register access with generic or SMSC behavior.
- Risks/study notes:
  - Bank access relies on open/read-or-write/close sequencing for every operation; failures mid-sequence still call close, which is good, but every access is expensive.
  - The autoneg retry heuristic is based on a “magic bit” comment and may be fragile across silicon revisions.
  - G12A support is effectively an adapter entry into the SMSC driver model rather than a standalone implementation.

## `sources/bpf-next/drivers/net/phy/micrel.c`
- Purpose: Large multi-family Micrel/Microchip PHY driver covering classic KSZ parts, switch-integrated PHYs, and newer LAN88xx/LAN88x4/LAN9645x devices. It combines common PHY handling, errata programming, cable test, stats, SQI/MSE, MDIX management, clocks, GPIO/LED tuning, and substantial PTP support.
- Important symbols/config:
  - Type/config tables: `struct kszphy_type` describes per-family quirks such as LED register, interrupt polarity mask, cable-diag register, pair mask, DLL delay bits, and strap-feature support. Instances like `ksz8081_type`, `ksz9131_type`, `lan8814_type`, `lan8841_type` parameterize many code paths.
  - Shared/private state:
    - `struct kszphy_priv` stores clock, LED mode, cached stats, PTP state, cable-test restore state.
    - `struct lan8814_shared_priv` shares package-level PTP clock state across multi-PHY packages.
    - `struct lan8842_priv` carries revision/PTP/stat state for LAN8842.
  - Core helpers:
    - Extended register access: `kszphy_extended_read/write`.
    - Interrupt and LED setup: `kszphy_config_intr`, `kszphy_setup_led`, `kszphy_parse_led_mode`.
    - RMII clock selection and reset persistence: `kszphy_rmii_clk_sel`, `kszphy_config_reset`, suspend/resume helpers.
  - Family-specific behavior:
    - KSZ80xx/88xx: MDIX config/readback, fiber mode, broadcast/NAND-tree disable, cable diagnostics.
    - KSZ9021/9031/9131: DT-driven RGMII skew programming, delay-mode setup, FLP/EDPD tuning, master-force workaround, errata handling, loopback.
    - KSZ9477: errata MMD write table, RX error stats, SQI/MSE APIs.
    - LAN8814/LAN8841/LAN8842/LAN9645x: extended-page accessors (`lanphy_*_page_reg`), link/FLF tuning, package-level/shared PTP, perout/extts GPIO routing, timestamp FIFOs, in-band config, errata programming, fast-link-down tunable, PHY stats.
  - Registration: `ksphy_driver[]` enumerates many `phy_driver` entries with per-model callbacks.
- Dependencies: broad use of phylib/genphy, ethtool netlink cable-test and PHY stats APIs, device tree (`of_*`), clocks, GPIO descriptors, PTP core/timestamping, skb queues, shared PHY package helpers, MMD/page accessors.
- Integration role: this is the main implementation unit for a wide slice of Micrel/Microchip Ethernet PHY support; the driver table is the dispatch nexus mapping PHY IDs to common and model-specific behaviors.
- Risks/study notes:
  - Extremely stateful file: page switching, MMD transactions, shared-package state, and PTP FIFOs make control flow hard to audit.
  - Hardware errata dominate many init paths; correctness depends on exact register sequences and timing (`usleep_range`, poll loops, forced speed changes).
  - There are several near-duplicate PTP flows (`lan8814_*` vs `lan8841_*`) and cable-test flows (`ksz9x31_*` vs `ksz886x_*`), increasing drift risk.
  - Some helpers ignore or partially check return values during multi-step programming; failures can leave partially configured hardware.
  - Best study order: `kszphy_type`/private structs -> common probe/reset/interrupt helpers -> one simple family (KSZ8081/KSZ9031) -> LAN8814/LAN8841 PTP block -> final `ksphy_driver[]` dispatch table.

## `sources/bpf-next/drivers/net/phy/microchip.c`
- Purpose: Driver for Microchip LAN88xx USB-Ethernet-integrated PHYs and LAN937x TX PHYs. It is much smaller than `micrel.c` and focuses on LAN88xx tuning, downshift, WOL-aware suspend, MDIX control, and a simple LAN937x TX MDIX path.
- Important symbols/config:
  - Private state: `struct lan88xx_priv` caches chip ID/rev, WOL options, and configured downshift count.
  - Page/TR access: `lan88xx_read_page()`, `lan88xx_write_page()`, and `lan88xx_TR_reg_set()` for 24-bit token-ring-like register writes on a special page.
  - Init tuning: `lan88xx_config_TR_regs()` programs a fixed table of TR registers; `lan88xx_config_init()` also enables zero-detect delay and applies downshift.
  - Tunables: `lan88xx_get_downshift()`, `lan88xx_set_downshift()`, exposed through `.get_tunable/.set_tunable`.
  - LAN937x TX path: `lan937x_tx_read_mdix_status()`, `lan937x_tx_set_mdix()`, `lan937x_tx_config_aneg()`, `lan937x_tx_read_status()`.
- Dependencies: phylib/genphy, `linux/microchipphy.h` / LAN78xx register definitions, device tree LED mode property `microchip,led-modes`, ethtool tunables, standard MMD/page helpers.
- Integration role: separate module for LAN88xx/LAN937x families that do not use the much larger `micrel.c` implementation style. The driver table has only two entries.
- Risks/study notes:
  - `lan88xx_config_TR_regs()` is a fixed sequence of magic writes with warning-only error handling per register; partial tuning is possible.
  - `lan88xx_link_change_notify()` resets/restarts hardware on `PHY_NOLINK` to work around stale `MII_LPA`, and also toggles forced-speed settings for a 100M workaround; this is nontrivial behavior hidden behind a notification hook.
  - Suspend intentionally skips power-down when WOL is enabled, so power-state behavior depends on `set_wol()`.
  - Good study path: `lan88xx_probe` -> page/TR helpers -> config/tunable flow -> link-change workaround -> concise LAN937x MDIX support.
