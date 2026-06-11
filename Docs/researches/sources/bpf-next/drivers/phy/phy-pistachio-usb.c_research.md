# Research: sources/bpf-next/drivers/phy/phy-pistachio-usb.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-pistachio-usb.c`
- Purpose: IMG Pistachio USB2 PHY provider that selects a reference-clock source/rate, programs FSEL straps, and polls for PHY/UTMI clocks plus VBUS fault status during power-on.
- Important symbols: `fsel_rate_map[]`, `USB_PHY_CONTROL1_*`, `USB_PHY_STRAP_CONTROL_*`, `USB_PHY_STATUS_*`, and `pistachio_usb_phy_power_on()`.
- Dependencies/integration: uses a syscon regmap from `img,cr-top`, one `usb_phy` clock, DT property `img,refclk`, and generic PHY provider registration.
- Risks/study notes: only power-on/off are implemented, with no separate init stage. The driver is strict about allowed clock-rate/FSEL combinations and fails fast on unsupported rates or a `VBUS_FAULT` status bit.
