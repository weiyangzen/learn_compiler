# Research: sources/bpf-next/drivers/net/phy/microchip.c

Source group: `group-002696-f9adeaa05059`
Grouped report: `Docs/researches/groups/group-002696-f9adeaa05059_research.md`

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
