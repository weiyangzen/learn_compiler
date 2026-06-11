# Research: sources/bpf-next/drivers/usb/phy/phy-twl6030-usb.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-twl6030-usb.c`
- Purpose: TWL6030 PMIC USB transceiver companion for OMAP/MUSB OTG, handling VBUS/ID detection, SRP, and VBUS drive control.
- Important symbols/config: `struct twl6030_usb` tracks IRQs, regulator, delayed/work items, and `linkstat`; key flows are `twl6030_usb_ldo_init()`, `twl6030_usb_irq()`, `twl6030_usbotg_irq()`, `twl6030_set_vbus()`, and `twl6030_start_srp()`.
- Dependencies/integration: uses TWL I2C register access (`twl_i2c_*`), MUSB mailbox notifications (`musb_mailbox()`), comparator registration (`omap_usb2_set_comparator()`), threaded IRQs, regulator control, and exposes cable state through the read-only `vbus` sysfs attribute.
- Risks/study notes: state updates in IRQ paths are only partially protected despite `lock` existing; probe uses manual `regulator_get()/put()` rather than devm; ID/VBUS behavior is encoded in literal register writes, so datasheet alignment matters; initial state detection is deferred to work rather than done synchronously.
