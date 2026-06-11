# Research: sources/bpf-next/drivers/media/usb/dvb-usb/Makefile

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/Makefile`
- Purpose: Makefile for the legacy `dvb-usb` subtree.
- Important symbols/configuration: builds `dvb-usb.o` from common core pieces plus `usb-urb.o`; per-driver object groupings map `CONFIG_DVB_USB_*` to concrete modules like `dvb-usb-a800.o`, `dvb-usb-dw2102.o`, etc.; `ccflags-y` adds include paths for frontends/tuners/common helpers.
- Integration role: ties Kconfig selections to actual module composition in the old framework.
- Risks: the files in `dvb-usb-v2` from this work item are not listed here, so this Makefile only explains the legacy side of the tree.
- Study notes: `usb-urb.o` is shared infrastructure reused by the legacy stack.
