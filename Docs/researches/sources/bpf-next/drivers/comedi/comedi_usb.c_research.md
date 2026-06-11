# Research: sources/bpf-next/drivers/comedi/comedi_usb.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/comedi_usb.c`
- Purpose: USB-side COMEDI glue for converting `hw_dev` into USB objects, auto-configuring COMEDI devices from USB probe/disconnect, and coordinating dual registration of COMEDI and USB drivers.
- Key symbols: `comedi_to_usb_interface()`, `comedi_to_usb_dev()`, `comedi_usb_auto_config()`, `comedi_usb_auto_unconfig()`, `comedi_usb_driver_register()`, `comedi_usb_driver_unregister()`.
- Dependencies: COMEDI core plus USB core (`usb_register()`, `usb_deregister()`, `interface_to_usbdev()`); assumes `dev->hw_dev` points at the `struct device` inside a `usb_interface`.
- Integration role: low-level USB COMEDI drivers use these wrappers from their `probe`/`disconnect` and module init/exit paths, passing optional `context` through to `auto_attach`.
- Risks: same type-assumption hazard as PCMCIA glue; no extra resource management here, so low-level USB drivers must handle device-specific teardown correctly.
