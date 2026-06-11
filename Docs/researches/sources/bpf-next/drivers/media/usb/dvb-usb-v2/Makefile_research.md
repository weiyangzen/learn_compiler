# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/Makefile

Source group: `group-002246-e1ea7a440301`
Grouped report: `Docs/researches/groups/group-002246-e1ea7a440301_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/Makefile`
- Purpose: object-to-config mapping for the `dvb-usb-v2` core and individual USB DVB drivers.
- Important symbols: `dvb_usb_v2-objs := dvb_usb_core.o dvb_usb_urb.o usb_urb.o`; each `obj-$(CONFIG_...) += ...` line emits the corresponding module/object for a Kconfig symbol.
- Dependencies/integration: paired directly with `Kconfig`; include-path additions expose frontend, tuner, and common media headers to all drivers in this directory.
- Risks: naming is mostly normalized as `dvb-usb-<driver>.o`, but `CONFIG_DVB_USB_ZD1301` adds plain `zd1301.o`, which is an inconsistency worth remembering when tracing module names/build outputs.
- Study notes: `mxl111sf` is split into one aggregate USB driver object plus separate `mxl111sf-demod.o` and `mxl111sf-tuner.o`, unlike the simpler single-object drivers.
