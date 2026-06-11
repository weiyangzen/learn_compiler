# Research: sources/bpf-next/drivers/phy/ti/phy-dm816x-usb.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-dm816x-usb.c`
- Purpose: DM816x USB PHY wrapper bridging old `usb_phy` OTG state and generic PHY init/runtime PM; mostly programs syscon bits and tune values rather than full power sequencing.
- Key symbols: `struct dm816x_usb_phy`, `dm816x_usb_phy_init()`, runtime suspend/resume toggling `usb_ctrl` bits per `instance`, and embedded `struct usb_phy phy` with `usb_otg` callbacks.
- Dependencies/integration/risk: depends on a `syscon` phandle, `refclk`, generic PHY, legacy `usb_add_phy_dev()`, and DT resource layout to infer `instance` from `usbphy_ctrl`. Risks are hardware-revision caveats called out in comments, minimal validation around reserved/shared `usb_ctrl`, and runtime PM code using `clk_enable/disable` after a one-time `clk_prepare()` in probe.
