# Research: sources/bpf-next/drivers/media/usb/dvb-usb/Kconfig

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/Kconfig`
- Purpose: Kconfig for the legacy `drivers/media/usb/dvb-usb` stack.
- Important symbols/configuration: base `CONFIG_DVB_USB` requires `DVB_CORE`, `USB`, `I2C`, and `RC_CORE`; `CONFIG_DVB_USB_DEBUG` gates extra debug; per-driver options select frontend/tuner subdrivers via `MEDIA_SUBDRV_AUTOSELECT`.
- Integration role: build-time dependency graph for legacy USB DVB drivers such as `a800.c`, `dw2102`, `ttusb2`, `dib0700`, and others.
- Risks: this file is for the older `dvb-usb` framework, not the `dvb-usb-v2` drivers also present in the prompt, so build behavior for the v2 files is defined elsewhere.
- Study notes: useful for understanding why old drivers pull in specific demod/tuner modules automatically.
