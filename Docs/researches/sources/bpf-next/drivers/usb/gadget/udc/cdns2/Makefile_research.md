# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/Makefile

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/Makefile`
- Purpose: object layout for the Cadence USBHS gadget driver.
- Important configuration: `cdns2-udc-pci.o` is assembled from `cdns2-pci.o cdns2-gadget.o cdns2-ep0.o`, with `cdns2-trace.o` added when tracing is enabled; custom include flags support generated trace headers.
- Integration role: shows a split between PCI transport, generic gadget/data-plane logic, and ep0-specific control handling.
- Study notes: trace support is a first-class part of the driver build.
