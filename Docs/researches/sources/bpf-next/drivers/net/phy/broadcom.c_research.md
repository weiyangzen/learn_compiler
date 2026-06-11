# Research: sources/bpf-next/drivers/net/phy/broadcom.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/broadcom.c`
- Purpose: the main Broadcom PHY driver for many BCM54xx/BCM52xx/BCMAC families. It covers init sequences, interrupt setup, RGMII delays, SerDes mode switching, BroadR-Reach support, WoL, suspend/resume, per-PHY stats, LED defaults, and optional BCM PTP attachment.
- Important symbols/config: `struct bcm54xx_phy_priv` holds stats, optional `bcm_ptp_private`, wake IRQ state, and BroadR-Reach mode. Core paths are `bcm54xx_config_init()`, `bcm54xx_suspend()/resume()`, `bcm54xx_phydsp_config()`, and the BroadR-Reach-specific `bcm5481x_*` / `bcm54811_*` routines. `bcm54xx_phy_probe()` allocates state, stats, PTP support, and optional wake GPIO IRQ.
- Dependencies: extensive reliance on `bcm-phy-lib.h`; integrates directly with `bcm-phy-ptp.c` via `bcm_ptp_probe/config_init/stop`. Uses OF properties (`brr-mode`, `enet-phy-lane-swap`), GPIO/IRQ wakeup, generic phylib C37/C22 helpers, and WoL helpers from the Broadcom library.
- Integration role: this is the umbrella driver table for a large set of Broadcom PHY IDs. It centralizes shared behaviors while dispatching model-specific init/config-aneg/read-status quirks. PTP is only attached when `bcm_ptp_probe()` accepts the model.
- Risks: many code paths depend on `phydev->dev_flags` and DT properties to select power, clock, wake, and interface behavior; board description errors can silently misprogram the PHY. BroadR-Reach mode changes both ability discovery and AN/status semantics, so users of `phydev->supported`/`advertising` need the mode correct early.
- Study notes: the file’s structure is layered: common BCM54xx init, model-specific patches, then specialized subfamilies (BroadR-Reach, fiber/SerDes, FET). The PTP hooks are intentionally thin wrappers around the separate PTP file.
