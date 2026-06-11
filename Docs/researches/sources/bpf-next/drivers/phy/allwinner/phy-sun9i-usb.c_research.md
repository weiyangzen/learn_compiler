# Research: sources/bpf-next/drivers/phy/allwinner/phy-sun9i-usb.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/allwinner/phy-sun9i-usb.c`
- Purpose: Allwinner sun9i USB PHY driver for either normal USB PHY or HSIC mode on a single instance.
- Important symbols/config: `struct sun9i_usb_phy` stores the generic PHY, PMU MMIO, reset, primary clock, optional HSIC clock, and interface type from `of_usb_get_phy_mode()`.
- Core logic: `sun9i_usb_phy_passby()` toggles AHB burst/align and ULPI bypass bits, plus HSIC-specific connect/force bits when relevant. `init()` enables clocks, deasserts reset, and enables passby; `exit()` disables in reverse order.
- Integration role: registers a simple PHY provider. Probe chooses clock/reset names based on whether DT requests `USBPHY_INTERFACE_MODE_HSIC`.
- Dependencies: clock/reset frameworks, OF USB PHY mode parsing, platform MMIO, generic PHY API.
- Risks/study notes: unlike `sun4i`, there is no extcon/OTG/VBUS management here; this driver is much narrower. Interface mode in DT directly changes required resource names, so DT mismatches will fail probe.
