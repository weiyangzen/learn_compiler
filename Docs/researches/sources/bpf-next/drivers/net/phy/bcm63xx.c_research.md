# Research: sources/bpf-next/drivers/net/phy/bcm63xx.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/bcm63xx.c`
- Purpose: minimal driver for Broadcom 63xx integrated PHYs, mainly interrupt setup and a small config quirk around pause capability.
- Important symbols/config: `MII_BCM63XX_IR` is both interrupt control/status. `bcm63xx_config_init()` globally masks interrupts, then unmasks duplex/speed/link events and forcibly sets pause support because ASYM_PAUSE is read-only per datasheet.
- Dependencies: generic phylib plus `bcm_phy_ack_intr()` / `bcm_phy_handle_interrupt()` from `bcm-phy-lib.h`.
- Integration role: exposes two `phy_driver` entries for the same hardware with different OUIs. Marked `PHY_IS_INTERNAL`.
- Risks: no custom status/config-aneg path, so correctness depends on generic phylib behavior fitting these internal PHYs. The pause-bit override is policy baked into init.
- Study notes: very small driver; useful as a reference for how Broadcom internal PHYs often reuse common interrupt helpers while only customizing register masks.
