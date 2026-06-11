# Research: sources/bpf-next/drivers/usb/core/Makefile

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/core/Makefile`
- Purpose: build manifest for `usbcore.o` and related USB core modules.
- Important symbols/config: `usbcore-y` aggregates the major USB core translation units; optional additions come from `CONFIG_OF`, `CONFIG_USB_XHCI_SIDEBAND`, `CONFIG_USB_PCI`, `CONFIG_ACPI`, and `CONFIG_USB_ONBOARD_DEV`. `ledtrig-usbport.o` is built separately under `CONFIG_USB_LEDS_TRIGGER_USBPORT`.
- Dependencies: reflects the composition of USB core and optional platform integrations.
- Integration role: useful map for locating where a symbol belongs in the monolithic `usbcore` object versus standalone helper modules.
- Study notes: `CFLAGS_trace.o := -I$(src)` shows trace object generation needs local include visibility.
