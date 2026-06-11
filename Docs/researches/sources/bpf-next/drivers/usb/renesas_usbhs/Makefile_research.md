# Research: sources/bpf-next/drivers/usb/renesas_usbhs/Makefile

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/Makefile`
- Purpose: object composition for the Renesas USBHS driver.
- Important symbols/config: base objects are `common.o mod.o pipe.o fifo.o rcar2.o rcar3.o rza.o rza2.o`; host support adds `mod_host.o`; gadget support adds `mod_gadget.o`.
- Dependencies/integration: `CONFIG_USB_RENESAS_USBHS` builds one combined `renesas_usbhs.o`; host/gadget roles are optional subfeatures layered onto the same core.
- Risks/study notes: the driver is intentionally monolithic, so shared state in `common/mod/pipe/fifo` underpins both HCD and UDC sides.
