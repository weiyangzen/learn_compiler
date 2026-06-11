# Research: sources/bpf-next/drivers/phy/sophgo/phy-cv1800-usb2.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/sophgo/phy-cv1800-usb2.c`
- Purpose: Sophgo CV1800/SG2000 USB2 PHY that mainly manages syscon mode bits and three clocks.
- Important symbols: `cv1800_usb_phy_set_mode()` toggles ID override and VBUS power bits for host/device/OTG; `cv1800_usb_phy_set_clock()` forces app/lpm/stb rates to fixed constants.
- Dependencies/config: regmap is taken from the parent device’s OF node via syscon; required clocks `"app"`, `"lpm"`, `"stb"` are acquired already enabled.
- Integration role: exposes one PHY to the USB controller and centralizes clock programming plus host/device mux state.
- Risks/study notes: `support_otg` is hard-coded false, so `PHY_MODE_USB_OTG` becomes a no-op rather than an error. A spinlock exists in the private struct but is unused. `dev_info()` logs every mode change, which may be noisy.
