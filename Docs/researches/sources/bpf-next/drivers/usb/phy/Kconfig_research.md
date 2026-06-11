# Research: sources/bpf-next/drivers/usb/phy/Kconfig

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/Kconfig`
- Purpose: Kconfig menu for legacy `usb_phy`/transceiver drivers in `drivers/usb/phy`.
- Important symbols/configuration: `USB_PHY` base symbol, per-driver symbols like `AB8500_USB`, `NOP_USB_XCEIV`, `AM335X_PHY_USB`, `USB_GPIO_VBUS`, `OMAP_OTG`, `USB_ISP1301`, `USB_MXS_PHY`, `KEYSTONE_USB_PHY`, `USB_ULPI`.
- Dependencies: encodes build-time relationships to platform families, gadget/host combinations, and helper symbols such as `EXTCON`, `USB_COMMON`, `USB_ULPI_VIEWPORT`.
- Integration role: determines which PHY/transceiver backends exist for MUSB and other USB controllers in this subtree.
- Risks: several entries rely on old `usb_phy` infrastructure and platform-specific symbols; config mismatch can defer or suppress controller bring-up. `NOP_USB_XCEIV` is a dependency for multiple “real” PHY drivers.
- Study notes: for this subset, the important paths are `AB8500_USB`, `NOP_USB_XCEIV`, `AM335X_PHY_USB`, `USB_GPIO_VBUS`, `OMAP_OTG`, `USB_ISP1301`, `USB_MXS_PHY`, and `KEYSTONE_USB_PHY`.
