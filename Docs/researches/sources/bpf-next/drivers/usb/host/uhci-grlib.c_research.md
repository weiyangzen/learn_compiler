# Research: sources/bpf-next/drivers/usb/host/uhci-grlib.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-grlib.c`
GRLIB/LEON platform glue for UHCI memory-mapped controllers, with `uhci_grlib_init()` probing controller endianness from `USBPORTSC1`, wiring generic non-PCI reset hooks, counting ports, and then using common UHCI core ops through `uhci_grlib_hc_driver`. Probe maps OF resources, allocates an HCD, maps IRQs, and registers with usbcore; remove/shutdown unwind those resources. Key risk is endian auto-detection from a register heuristic, plus reliance on shared core logic for hardware that may differ subtly from PCI UHCI.
