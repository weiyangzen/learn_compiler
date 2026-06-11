# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/Kconfig

Source group: `group-002246-e1ea7a440301`
Grouped report: `Docs/researches/groups/group-002246-e1ea7a440301_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/Kconfig`
- Purpose: Kconfig menu for the `dvb-usb-v2` framework and its per-device drivers.
- Important symbols: root `CONFIG_DVB_USB_V2` depends on `DVB_CORE && USB && I2C`; child configs such as `DVB_USB_AF9015`, `DVB_USB_AF9035`, `DVB_USB_MXL111SF`, `DVB_USB_RTL28XXU` add device-specific modules and `select` required demod/tuner helpers.
- Dependencies/integration: this file drives which objects in `drivers/media/usb/dvb-usb-v2/Makefile` are built and which frontend/tuner modules must be available.
- Risks: many `select`s are conditional on `MEDIA_SUBDRV_AUTOSELECT` and sometimes `VIDEO_DEV`, so the final dependency closure is not obvious from a single entry alone.
- Study notes: `DVB_USB_AF9015` explicitly depends on `I2C_MUX`, matching the AF9015 driver’s I2C-gated multi-tuner design in `af9015.c`.
