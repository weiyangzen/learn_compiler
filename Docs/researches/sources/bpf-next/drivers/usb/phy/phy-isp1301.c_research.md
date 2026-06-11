# Research: sources/bpf-next/drivers/usb/phy/phy-isp1301.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-isp1301.c`
- Purpose: I2C driver for the NXP ISP1301 USB transceiver.
- Important symbols: `struct isp1301`, `isp1301_phy_init`, `isp1301_phy_set_vbus`, `isp1301_get_client()`, SMBus register write/clear helpers.
- Dependencies/configuration: depends on `linux/usb/isp1301.h`, I2C/SMBus access, legacy `usb_phy`, DT compatible `"nxp,isp1301"`, and a single global fallback client for non-DT systems.
- Integration role: initializes ISP1301 mode/OTG control registers, exposes a `usb_phy`, and provides a helper for other code to retrieve the backing I2C client.
- Risks: the driver keeps a global `isp1301_i2c_client`, so non-DT support assumes a single chip. Probe does not check `usb_add_phy_dev()` return value in the visible code.
- Study notes: initialization is purely register programming; there is no IRQ/status handling in this file.
