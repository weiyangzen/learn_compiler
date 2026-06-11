# Research: sources/bpf-next/drivers/phy/phy-google-usb.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-google-usb.c`
- Purpose: Google USB2 PHY provider with Type-C orientation awareness; it toggles PHY VBUS-valid signaling and performs a fixed register/clock/reset bring-up sequence.
- Important symbols: `struct google_usb_phy` and `struct google_usb_phy_instance`; register fields under `USBCS_USB2PHY_CFG*` and `USBCS_PHY_CFG1_*`; callbacks `google_usb2_phy_init()`, `google_usb2_phy_exit()`, `google_usb_set_orientation()`, and DT xlate `google_usb_phy_xlate()`.
- Dependencies/integration: depends on syscon/regmap lookup by phandle args, a named MMIO resource `usbdp_top`, bulk clocks/resets, runtime PM state checks, the generic PHY framework, and the Type-C switch API.
- Risks/study notes: only one PHY instance (`GOOGLE_USB2_PHY`) is implemented. `regmap_read()` return codes are ignored in the visible paths, and orientation changes only update registers when the parent device is runtime-active, so correctness depends on surrounding PM policy.
