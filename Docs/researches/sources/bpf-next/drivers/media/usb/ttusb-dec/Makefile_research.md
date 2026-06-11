# Research: sources/bpf-next/drivers/media/usb/ttusb-dec/Makefile

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/ttusb-dec/Makefile`
- Purpose: build rules for DEC transport plus its frontend shim.
- Important symbols: `obj-$(CONFIG_DVB_TTUSB_DEC) += ttusb_dec.o ttusbdecfe.o`.
- Integration role: transport/control logic and the pseudo-frontend driver are split across two objects.
