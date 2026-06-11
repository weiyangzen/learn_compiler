# Research: sources/bpf-next/drivers/phy/allwinner/phy-sun50i-usb3.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/allwinner/phy-sun50i-usb3.c`
- Purpose: minimal Allwinner H6 USB3 PHY driver that powers up and tunes the USB3 portion of the combo PHY.
- Important symbols/config: `struct sun50i_usb3_phy` stores single clock, reset, MMIO region, and `struct phy`. Register programming focuses on `SUNXI_PHY_EXTERNAL_CONTROL`, `SUNXI_PIPE_CLOCK_CONTROL`, `SUNXI_ISCR`, and `SUNXI_PHY_TUNE_{LOW,HIGH}`.
- Core logic: `sun50i_usb3_phy_open()` forces external VBUS, enables SSC/reference clocks, opens PIPE clocking, forces USB2 VBUS detect bits, writes a hardcoded low-tune value, and programs several TX swing/de-emphasis/LOS fields from BSP-derived constants.
- Integration role: provides only PHY `init`/`exit`, registers as a simple OF PHY provider, and relies on consumers for higher-level USB controller integration.
- Dependencies: clock/reset framework, platform MMIO, generic PHY API.
- Risks/study notes: tuning values are explicitly copied from vendor BSP with limited explanation, so signal-quality changes require hardware validation. No runtime power management or mode switching is present.
