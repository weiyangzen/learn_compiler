# Research: sources/bpf-next/drivers/usb/class/Makefile

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/class/Makefile`
Purpose: build wiring for USB class driver objects.

Important symbols/configuration:
- `obj-$(CONFIG_USB_ACM) += cdc-acm.o`
- `obj-$(CONFIG_USB_PRINTER) += usblp.o`
- `obj-$(CONFIG_USB_WDM) += cdc-wdm.o`
- `obj-$(CONFIG_USB_TMC) += usbtmc.o`

Dependencies/integration:
- Directly ties Kconfig symbols to object compilation.

Risks:
- None beyond standard config/build linkage.

Study notes:
- Confirms that `cdc-acm.c`, `cdc-wdm.c`, and `usblp.c` are standalone module entry points in this subset.
