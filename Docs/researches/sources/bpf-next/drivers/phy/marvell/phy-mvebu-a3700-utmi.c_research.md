# Research: sources/bpf-next/drivers/phy/marvell/phy-mvebu-a3700-utmi.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-a3700-utmi.c`
- Purpose: Armada 3700 UTMI PHY driver for the USB2 side of host-only and OTG-capable ports.
- Important symbols: `mvebu_a3700_utmi_caps` selects `usb32` register layout differences; `mvebu_a3700_utmi_phy_power_on()` sets PLL divisors, enables misc USB2 power bits, optionally powers OTG and disables charger detection, then polls three calibration-done bits plus PLL lock.
- Dependencies/integration: MMIO UTMI block plus syscon regmap `"marvell,usb-misc-reg"`, OF match data for host vs OTG compatibles, generic PHY provider.
- Risks: `power_off()` accesses `USB2_PHY_CTRL()` through `utmi->regs` with raw `readl/writel`, while `power_on()` correctly updates that register through `utmi->usb_misc`; that mismatch is a likely bug because those control bits are documented as “USB miscellaneous registers,” not PHY-local registers.
- Study notes: probe explicitly powers the PHY off after creation, so later consumers start from a known state.
